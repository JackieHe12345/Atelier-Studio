<p align="center">
  <a href="Engineering%20Reference.md">English Engineering Reference</a> ·
  <a href="Engineering%20Reference%20%28%E4%B8%AD%E6%96%87%29.md">中文技术概况</a><br>
  <a href="https://github.com/JackieHe12345/Atelier-Studio/blob/main/README.md">English README</a> ·
  <a href="https://github.com/JackieHe12345/Atelier-Studio/blob/main/README%20%28%E4%B8%AD%E6%96%87%29.md">中文 README</a>
</p>

<a id="overview"></a>

# Atelier Studio Engineering Reference

**Studio V1.1.15** · macOS 13+ · Apple Silicon

Atelier Studio offers three ways to play a recording. You can listen in the original format, have the Mac calculate more samples per second, or hear the track through a chain of effects. All three paths need an answer to one question. **Which part of the recording should reach the headphones right now?**

A digital recording stores a number for each channel at regular intervals. Each number is a **sample**. In stereo, the left and right samples for one instant form a **frame**. A 44.1 kHz recording contains 44,100 frames per second. Ten seconds into the track, 441,000 frames have gone by.

| Workspace | What you do | What the code has to get right |
|---|---|---|
| [01　Upsampling](#upsampling) | Convert 44.1 kHz to 192 kHz | Calculate 147,900 more frames per second without changing the duration. |
| [02　Pure Playback](#pure) | Drag the playhead from 10 to 30 seconds | Honour the seek even if the device is already asking for more audio. |
| [03　Mastering](#mastering) | Apply effects and save the result | Account for plug-in delay so both ends of the recording survive. |
| [04　Application shell](#shell) | Open Settings during playback | Change the visible page without interrupting the audio device. |

Each chapter starts with an action in the app. Expand the sections below it for diagrams, implementation details and tests. The desktop application uses C++17 and JUCE, with Core Audio for devices, Accelerate for numerical work and Objective-C++ for native window events. Excerpts follow the implementation and omit some arguments and helpers. Each chapter also includes one self-contained example marked “runnable”.

For background on sampling, DSD and converters, see the [English audio glossary](https://github.com/JackieHe12345/Atelier-Studio/blob/main/Terms%20Used%20in%20Audio%20%28Audiophile%29%20Discussion.md) · [Audio/Audiophile 术语说明](https://github.com/JackieHe12345/Atelier-Studio/blob/main/Terms%20Used%20in%20Audio%20%28Audiophile%29%20Discussions%20%28%E4%B8%AD%E6%96%87%29.md).

<a id="upsampling"></a>

## 01　Upsampling and format conversion

### How can a second of music contain 147,900 more frames and still last a second?

At 192 kHz the device consumes 192,000 frames each second. Feed it the original 44,100 frames at that rate and they would last about 0.23 seconds. To keep the speed and pitch intact, the player calculates 192,000 stereo pairs at new, more closely spaced instants over the same second. This is **resampling**. Raising the rate is called **upsampling**.

**Where do the new values come from?** Number the first frame zero. Output frame 160 falls at `160 × 44,100 ÷ 192,000 = 36.75` on the original timeline. The file has frames 36 and 37, but no recorded value at 36.75. The renderer takes nearby samples, multiplies each by a weight and adds the results. That calculation is **interpolation**. The Filter setting determines how far to look and how much weight to give each sample.

**How do CPU cores share the work?** Divide a block of 1,024 output frames among four jobs. The first writes frames 0 through 255, the second writes 256 through 511, and so on. Each job can read the whole recording but writes only its own range. The second job can finish first without reversing the music.

```cpp
// DSP.cpp · count is the block length. start locates it in the track.
parallelJobs(jobs, [&](int j) {
    const int begin = count * j / jobs;
    const int end = count * (j + 1) / jobs;
    for (int i = begin; i < end; ++i)
        interpolateStereo(start + i, left[i], right[i]);
});
// All jobs have finished. The meter now receives both channels in order.
if (rawSink) rawSink(left, right, count);
```

Some calculations cannot be split this way. Rounding a high-precision value to an integer leaves a small error. With error feedback enabled, that error contributes to the next input. Frame 256 now depends on what happened at frame 255. The left and right channels can still run concurrently, but each channel must advance in order. The DSD modulator later in this chapter follows the same rule.

**How to check.** Process the same recording in one pass and in blocks, using the same filter and random seed. Compare corresponding samples around the joins. A one-frame shift or an unintended reset of the feedback history can show up at those boundaries.

<details>
<summary><strong>Diagram · Timing and filter construction</strong></summary>

```mermaid
flowchart TD
    A["RenderOptions + file identity"] --> B["loadAudioForConversion"]
    B --> C["AudioData · L/R"]
    C --> D{"Output"}
    D -->|PCM| E["renderPcmStage · double"]
    E --> F["Raw meter / temporary PCM"]
    F --> G["finalizePcmStage · WAV"]
    E --> H["StreamSink · monitor"]
    D -->|DSD| I["renderDSD · interpolation + DSM"]
    I --> J["DSF"]
    I --> K["DsdWireSink · DoP"]
    I --> L["Decode actual bits"]
    L --> H
```

#### 1.1　Identify the recording before using its measurements

Suppose a scan finishes and the user bounces a new mix to the same path. The cached peak still looks plausible, but belongs to a different recording. `ProgramConversion.cpp` builds an identity from the path, device number, inode, byte count and nanosecond modification and status-change timestamps. It compares that identity with the import record at job start, then checks again after decoding and after a fresh measurement.

```cpp
// ProgramConversion.cpp · renderProgramFile
const auto id = fileIdentity(input);
if (id.isEmpty() || (expected.isNotEmpty() && expected != id))
    return fail("Input changed before conversion");

const bool directDsd = isDsdFile(input) && options.mode == Mode::PCM;
const bool writeFile = hasDestination && !auditionOnly && !sourceOnlyScan;

AudioData audio;
auto decode = [&] {
    if (!loadAudioForConversion(input, audio, options, error, &cancel, progress))
        return false;
    // The path may have been replaced while the decoder was reading.
    return fileIdentity(input) == id && !audio.left.empty();
};
```

`ProgramCache` protects the small measurement record with a mutex and leaves decoding and convolution outside the lock. The metadata check costs the same for a short clip and a full album. It detects ordinary replacements without comparing every byte. `AudioData` stores each channel in a separate `std::vector<double>` alongside the rate, original bit depth and DSD provenance. Subsequent processing works in blocks, although the decoded input can occupy memory for the whole track.

| Input → output | Route taken | Important distinction |
|---|---|---|
| PCM → PCM | Try `readPrecisionPcm`, fall back to a JUCE reader as appropriate, then enter `renderPcmStage` | Equal rates bypass interpolation. Gain and word length can still change. |
| PCM → DSD | `renderDSD` interpolates directly at the target bit clock and modulates each channel | Each target instant yields one bit per channel. |
| DSD → PCM | `readDirectDsd` filters on the native bit grid and evaluates the requested PCM clock | The result already has the destination rate. |
| DSD → DSD | The standard `loadAudio` path reconstructs at 176.4 kHz before interpolation and remodulation | This path widens float samples to double. It produces a new bitstream. |

#### 1.2　Where does output frame 160 land?

Number frames from zero. Each output frame advances the input coordinate by 44,100 / 192,000, or 147 / 640 of a frame. Frame 160 lands at 36.75. Frame 640 lands exactly at 147. The integer part tells us where to read. The fraction tells us which set of weights to apply.

```cpp
// DSP.cpp · Kernel · regular polyphase table
const int phases = outRate / std::gcd(inRate, outRate);
const int64_t t = int64_t(outputFrame) * inRate;
const int64_t base = t / outRate;
const int phase = int((t % outRate) / (outRate / phases));
const double* h = table.data() + size_t(phase) * taps;

// Both ends are padded. L and R use weights for the same instant.
const auto first = pad + base - before;
vDSP_dotprD(left  + first, 1, h, 1, &l, vDSP_Length(taps));
vDSP_dotprD(right + first, 1, h, 1, &r, vDSP_Length(taps));
```

There are 640 fractional positions. Frame 160 selects row 480 because 480 / 640 = 0.75. At frame 640, row zero applies again, now 147 source frames farther along. Every worker computes its coordinate from an absolute frame index. Changing block boundaries cannot change that coordinate or require passing a floating-point accumulator to the next worker.

**Runnable · Python 3.** This isolates addressing from the filter. Try a different reduced ratio or split the work at frame 159 to investigate timing independently of convolution.

```python
from math import gcd

def position(frame, src=44100, dst=192000):
    base, remainder = divmod(frame * src, dst)
    return base, remainder // gcd(src, dst)

assert position(160) == (36, 480)
assert position(640) == (147, 0)
assert position(192000) == (44100, 0)
whole = [position(i) for i in range(1280)]
split = [position(i) for start, end in [(0, 159), (159, 1280)]
         for i in range(start, end)]
assert split == whole
```

#### 1.3　From a Filter selection to one row of coefficients

The polyphase lookup assumes `h` already exists. A value between samples depends on a neighbourhood of input values. The linear-phase branch tapers a finite sinc with a Kaiser window. The Studio family holds the bandwidth factor at 0.99 and the window parameter at 18. That leaves length and phase as meaningful comparisons. Length sets the work per dot product. Phase determines how energy is distributed in time.

| IDs in `SelectionCatalog.h` | Menu | Table construction |
|---|---|---|
| 12 / 16 | Linear · Studio 4096 / 8192 | Evaluate a shifted windowed sinc about a symmetric prototype. |
| 15 / 13 | Minimum · Studio 4096 / 8192 | Form a causal response from the real cepstrum of the log magnitude. |
| 17 / 18 / 19 | Intermediate · Studio 8192 | Interpolate unwrapped phase with weights 0.25 / 0.50 / 0.75. |

The minimum-phase branch floors magnitudes at `1e-15` before taking logarithms. After an inverse transform to the real cepstrum, it retains the zero and Nyquist terms, doubles positive-time terms and clears negative-time terms. A forward transform, complex exponential and inverse transform recover the impulse. This supplies the second endpoint for the intermediate-phase design.

```cpp
// DSP.cpp · intermediateImpulse · each phase array has been unwrapped
for (size_t k = 0; k <= n / 2; ++k) {
    const double angle = (1.0 - mix) * lpPhase[k] + mix * mpPhase[k];
    mixed[k] = std::polar(std::abs(lp[k]), angle);
    if (k > 0 && k < n / 2)
        mixed[n - k] = std::conj(mixed[k]);
}
fft(mixed, true);
```

Consider phases reported as +179° and −179°. An arithmetic average of those wrapped values gives 0°. Unwrapping each trace along the frequency axis removes jumps of ±2π before interpolation. A setting of 0.50 gives equal weight to the two phase traces. Blending two rendered signals instead could cancel opposing components and change the magnitude response. Here the design starts with the linear prototype’s magnitude. Truncating the impulse still calls for a frequency-response check.

```cpp
// Kernel · one row per fractional position
const double ratio = std::min(1.0, double(outRate) / inRate);
const double fc = 0.5 * profile.bandwidth * ratio;
const int taps = 2 * int(std::ceil(profile.taps / (2.0 * ratio)));
for (int p = 0; p < phases; ++p) {
    double* row = table.data() + size_t(p) * taps;
    double sum = 0;
    for (int j = 0; j < taps; ++j) {
        const double x = j - before - double(p) / phases;
        row[j] = evaluateImpulse(x, fc);  // Windowed sinc or prototype interpolation.
        sum += row[j];
    }
    if (!std::isfinite(sum) || std::abs(sum) < 0.01) throw InvalidKernel{};
    for (int j = 0; j < taps; ++j) row[j] /= sum;
}
```

Feed a constant 0.25 into the filter. Away from file boundaries, every output should equal 0.25. Normalising each row to a sum of one enforces that invariant. A single normalisation across the entire bank could leave alternating high and low rows, creating periodic modulation even on a constant input. When downsampling, the cutoff contracts with `ratio` and the kernel expands by its reciprocal, rounded up to an even length.

640 × 8192 × 8 bytes comes to **40 MiB**. `parallelRanges` can build rows independently. Paths that permit a fractional table switch to 256 rows and interpolate six neighbouring responses when the bank would exceed 8192 phases or 2²⁴ coefficients. Wrapping past either end of the bank also moves the input origin by a frame. For minimum and intermediate phase, `outputExtent` inspects the last nonzero samples and allows the response to extend beyond nominal duration. Exact trailing zeros can shorten this extension without imposing a threshold on quiet decays.

</details>

<details>
<summary><strong>PCM output, gain and quantisation</strong></summary>

#### 1.4　Why keep doubles until the 24-bit write?

Interpolation changes the instants at which the waveform is sampled. A new peak may fall between two original samples. `renderPcmStage` can send one block to three consumers. Temporary storage keeps doubles, `RawPcmSink` gets double pointers for measurement, and `StreamSink` gets a float copy for monitoring. Audition can skip file output. An online export also waits for the device to finish playing.

```cpp
// renderPCM · staged path, up to 16,384 frames per block
parallelJobs(jobs, [&](int j) {
    for (int i = count*j/jobs; i < count*(j+1)/jobs; ++i)
        interpolateStereo(start+i, L[i], R[i]);
});
// All partitions have joined. Consumers see the original time order.
if (out)     writeDoublePlanes(*out, L, R, count);
if (rawSink) rawSink(L, R, count);
if (sink && !sink(monitorCopy(start, L, R, count))) throw Cancelled{};
```

The PCM-to-PCM rules in `PcmLevel.h` branch on the **source true peak**. With programme material at −0.20 dBTP, the input drops by 0.35 dB. At −0.80 dBTP neither stage changes gain. At exactly −1.20 dBTP the output gains 0.60 dB. The upper comparison is strictly greater than −0.55. The lower comparison includes −1.20. The measured post-conversion peak helps diagnose overloads, while the source peak selects the gain branch in this version.

```cpp
// PcmLevel.h + ProgramConversion.cpp · non-silent PCM file export
const double preDb = sourceDb > -0.55 ? -0.55 - sourceDb : 0.0;
const double postDb = sourceDb <= -1.20 && rawPeak > 0 ? 0.60 : 0.0;
// preDb was applied before interpolation. Pass two uses only postDb.
const double finalSample = storedDouble * std::pow(10.0, postDb/20.0);
```

A temporary file costs an extra disk round trip. It avoids running the long convolution twice and permits a final gain change without first rounding to integers. At 192 kHz stereo, `192000 × 2 × 8` bytes per second amounts to about **879 MiB** for five minutes. This monitor tap precedes final gain and quantisation, a detail that matters when comparing an audition against a saved file.

#### 1.5　What the quantiser remembers

Signed 24-bit PCM spans −8,388,608 through +8,388,607. Multiplying floating-point +1.0 by 2²³ lands one code above the positive limit. `PcmQuantizer` distinguishes this endpoint from a genuinely excessive input. A caller can permit that endpoint to round down. Non-finite values and other excursions set the clipping flag. A 32-bit IEEE float destination uses a separate floating-point write path.

| Menu | Added before rounding | State retained |
|---|---|---|
| None | Nothing | No feedback history in use |
| TPDF | Sum of two centred uniform draws | Position in the random sequence |
| NS16 / Adaptive (TPDF) | TPDF and order-16 error feedback | Per-channel random state and errors, with the coefficient set nearest the destination rate |
| NS1 / No dither | Negative of the previous error | One active error per channel |

```cpp
// PcmQuantizer::process · work in units of one output code
double feedback = 0.0;
for (int k = 0; k < order; ++k)
    feedback += coeff[k] * errors[ch][k];
const double u = sample * scale + feedback;
double code = __builtin_roundeven(u + noise);
code = checkAndLimit(code, sample, scale, clipped);
if (order > 0) {
    for (int k = order - 1; k > 0; --k) errors[ch][k] = errors[ch][k-1];
    errors[ch][0] = code - u;   // Measure against the value before adding noise.
}
```

Explicit ties-to-even rounding protects this decision if upstream software changes the thread’s rounding mode. Adaptive selects coefficients for the output clock when the quantiser is built. It does not learn from the music during playback. Keeping the quantiser outside the block loop prevents restarting a random sequence every 16,384 frames. The mastering `PcmWriter` in Chapter 3 uses this same class.

</details>

<details>
<summary><strong>DSD256 and the ninth-order modulator</strong></summary>

#### 1.6　Switching the destination to DSD256

File identity, decoding, source analysis and the interpolation kernel still apply. For a DSD destination with a nonzero measured source peak, `renderProgramFile` computes input gain as `−1.10 − sourceDb`. The clock now calls for **11,289,600** decisions per channel per second. `renderDSD` checks the interpolated peak and drives the modulator at half amplitude, establishing the convention that PCM 0 dBFS corresponds to 50% modulation.

```cpp
// DSP.cpp · renderDSD · each DSM lives for the entire track
DSM leftMod(rate, leftSeed, profile), rightMod(rate, rightSeed, profile);
for (int64_t start = 0; start < frames; start += 32768) {
    const int n = int(std::min<int64_t>(32768, frames-start));
    interpolateInParallel(start, n, drive);
    checkDrivePeak(drive, n);
    parallelJobs(2, [&](int ch) {
        auto& mod = ch ? rightMod : leftMod;
        clearBytes(bytes[ch]);
        for (int i = 0; i < n; ++i) {
            const unsigned bit = mod.tick(0.5 * drive[ch][i]);
            bytes[ch][i/8] |= bit << (i%8);   // DSF stores the earliest bit first at bit 0.
        }
    });
    deliver(bytes, start, n);
}
```

32,768 decisions fill 4,096 bytes per channel. Interpolation can split work across time because each position reads known source data. Modulation splits across channels here because advancing one tick requires the previous tick’s error. Starting independent modulators on successive time slices would repeatedly erase feedback history.

#### 1.7　Where DSD9 design ends and execution begins

`DsdProfiles.h` and `SelectionCatalog.h` jointly determine what the menu offers. DSD5 / Headroom and DSD7 / Audio Precision are available at 64×, 128× and 256×. DSD9 / Ultra 256 is specific to 256×. Changing the clock changes the physical frequencies represented by a fixed set of poles and zeros. The ninth-order design is tied to 11.2896 MHz.

**Offline design · Python, NumPy and SciPy.** Treat quantisation error as an input. The noise transfer function, or NTF, describes how that error reaches the output. Seven zeros follow Legendre nodes across the audio band. One additional conjugate pair sits near ±92.696 kHz. The offline search considers normalised error power over both 20 Hz–20 kHz and 20–100 kHz, with constraints on full-band gain and pole radius. Optimising only the first band could move the cost into the second.

```python
# design_dsd9_v103.py · turn an accepted design into sections
nodes, _ = np.polynomial.legendre.leggauss(7)
audio = np.exp(2j * np.pi * nodes * 20000 / fs)
extra = np.exp(2j * np.pi * np.array([-fz, fz]) / fs)
sos = zpk2sos(np.r_[audio, extra], poles, 1, pairing="nearest")
_, response = sosfreqz(sos, worN=grid, fs=fs)
assert len(poles) == 9 and max(abs(poles)) <= 0.985000001
assert max(abs(response)) < 1.33002
```

Development used a constrained SLSQP search. The reproduction script uses the accepted parameters, generates the contents of `DsdNineUltra.h` and compares them byte for byte. A run over 1,048,577 frequencies returned a peak NTF magnitude of **1.330007486** and a largest pole radius of **0.985**. These results check the linear model and coefficient generation. The one-bit decision is nonlinear, so the running system still needs overload detection.

**Per-bit execution · C++17.** One first-order section and four second-order sections give order nine. All five share an update rule, with zero quadratic terms in the first-order section. Each tick reads the old section states, makes one binary decision and then propagates the error through the sections. This order keeps the decision from seeing a mixture of old and newly written feedback.

```cpp
// DsdModulator.h · DSM::tickNinth · one tick on one channel
double feedback = 0;
for (const auto& s : state) feedback += s.z1;
const double u = x + feedback;
const double y = u + smallDither() >= 0 ? 1.0 : -1.0;
double e = y - u;
for (size_t k = 0; k < state.size(); ++k) {
    auto& s = state[k];
    const auto& c = sections[k];
    const double old = s.z1;
    s.z1 = s.z2 + (c.b1 - c.a1)*e - c.a1*old;
    s.z2 =        (c.b2 - c.a2)*e - c.a2*old;
    if (!std::isfinite(s.z1) || !std::isfinite(s.z2) ||
        std::abs(s.z1) > 32 || std::abs(s.z2) > 32)
        throw ModulatorOverload{};
    e += old;    // Pass this section's output to the next section.
}
return y > 0;
```

The small perturbation belongs to the binary decision and is independent of the PCM TPDF menu. The fifth-order path keeps five recursive states. The seventh-order path uses four sections. A shared `tick` interface lets packing, cancellation, progress reporting and monitoring operate independently of order.

</details>

<details>
<summary><strong>DSD reconstruction, DoP and file delivery</strong></summary>

#### 1.8　The reverse path and the delivery boundary

With DSD input and 192 kHz PCM output, the task is to attenuate ultrasonic noise before evaluating a sparser time grid. The direct reconstruction path in `DirectDsdPcm.inc` accepts DSD64, 128 and 256. Its cutoff is `min(40000, 0.5 × target rate × bandwidth factor)`. At 192 kHz this caps the passband design at 40 kHz. At 44.1 kHz with a factor of 0.99 the result is 21,829.5 Hz.

```cpp
// DirectDsdDecoder::transform · L in the real part, R in the imaginary part
auto filtered = inverseFFT(fft(stereoBlock) * kernelSpectrum);
scaleByInverseSize(filtered);
addSavedOverlap(filtered, previousTail);
saveSecondHalf(filtered, previousTail);
for (int64_t q = outputFrames; q < total; ++q) {
    const int64_t t = q * nativeRate;
    const auto at = t / targetRate + delay - written;
    if (at + 6 >= hop) break;   // Wait for the right-hand neighbours.
    emit(interpolate12(at, t % targetRate));
}
```

A real impulse acts independently on real and imaginary input components, so both channels share one complex FFT. Overlap-add carries the second half into the next block. Another eleven historical values support a twelve-point fractional delay over offsets −5 through +6. This entry branches on `profile.minimum` for minimum-phase versus symmetric reconstruction. The intermediate-phase procedure in 1.3 belongs to the other kernel path.

**DoP output**

Each DoP carrier frame holds sixteen DSD bits per channel. DSD256 therefore requires a 705.6 kHz carrier. `DopPacking.h` reverses the DSF bit order, alternates 0x05 and 0xFA using absolute frame numbers and fills unused positions in the final frame with an idle pattern. The renderer can also decode the actual generated bits into a 176.4 kHz monitor signal. `DsdWireSink` and `StreamSink` carry these two representations.

**Online file delivery**

An online PCM export still has one step left. `ClockedOutput` tracks generated, played and metered frames separately. After production ends, `waitForPlayback` waits for the audio queue to drain, the device tail to expire and the meter to catch up. Only then does `finalizeProgramOutput` process the stored doubles. Interruption or cancellation prevents this unfinished online conversion from replacing the destination.

**Verification.** `pcm_level_dec15.cpp` checks both sides of the thresholds. `design_dsd9_v103.py` verifies coefficient reproduction. For a boundary experiment, place a single impulse on either side of a block boundary and compare the first nonzero position, trailing response and quantised results with a fixed seed.

</details>

[Next · 02 Pure Playback](#pure)

<a id="pure"></a>

## 02　Pure Playback

### What happens when you drag the playhead from 10 to 30 seconds?

Start with uninterrupted playback. Every few milliseconds, the Mac’s audio system, Core Audio, calls a function supplied by the player to fill a small buffer with the next stretch of sound. That function is the **audio callback**. If the device asks for 256 frames at 44.1 kHz, the buffer holds `256 ÷ 44,100 ≈ 5.8` milliseconds of music. If the next buffer arrives late, you may hear a gap.

Atelier Studio runs a separate playback process called `JhPurePlayer`. It checks the device’s format, decodes the track and arranges the data in the order the device expects. Preparing a whole track takes storage and can delay startup. Once playback starts, the callback can copy the next stretch directly without decoding a file or waiting for a screen update.

**Where does the copy start?** The player keeps one number indicating the next frame to read. The code calls it the **cursor**. The progress bar shows minutes and seconds. The cursor counts frames. The sample rate converts one to the other.

| What happens | Where the next read starts |
|---|---|
| Playback reaches 10 seconds | Frame 441,000, or 10 × 44,100 |
| The device takes 256 frames | Frame 441,256, about 10.006 seconds |
| The listener seeks to 30 seconds | Frame 1,323,000, or 30 × 44,100 |

**What if the seek and the device request overlap?** Suppose the callback reads 441,000 and calculates 441,256 as the next position. Before it writes that value back, the user seeks to 30 seconds and the player changes the cursor to 1,323,000. Writing 441,256 unconditionally would erase the seek. The listener would drag the playhead forward and still hear the old passage.

The player makes the update conditional. **Advance the cursor only if it still holds the value we read.** The check and the write happen in one indivisible operation called an atomic compare-and-exchange. If the position has changed, the callback recalculates from the new position.

```cpp
// PureCursor.h · ordinary PCM playback. Positions and counts are in frames.
auto first = cursor.load(std::memory_order_relaxed);
int64_t take;
do {
    // Near the end, there may be fewer frames left than requested.
    take = std::min<int64_t>(requested, frames - first);
    // On failure, first receives the current position. Recalculate take.
} while (!cursor.compare_exchange_weak(first, first + take,
                                       std::memory_order_relaxed));

// The range is now fixed. stride is the number of bytes in a frame.
if (take > 0)
    std::memcpy(dst, samples + first * stride, take * stride);
if (take < requested)
    silence(dst + take * stride, requested - take);
```

In this example the retry reads 256 frames starting at 1,323,000 and leaves the cursor at 1,323,256. The reverse ordering matters too. If the callback has already secured a block when the seek arrives, that block can still play. The new position applies to the next request. The player cannot recall sound already sent to the device.

### What if the final block is shorter than the device request?

Here is a small test run against the playback cursor. It contains 125 frames numbered 0 through 124. Seek to frame 123 and only frames 123 and 124 remain. The device asks the player to fill nine slots. The player must deliver both remaining frames and write silence into the other seven. This preserves the end of the track and keeps old audio in the buffer from playing again.

| Nine slots requested | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| Buffer contents | Frame 123 | Frame 124 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

That is why the code calls `silence`. PCM stores the signal as a series of numerical samples. In signed PCM audio, zero represents silence. Another transport, DoP, carries DSD music inside PCM frames. The device recognises those frames by a pair of alternating markers. Until the device stops requesting data, even idle frames at the end need the correct markers. Section 2.6 below shows the byte layout and the seek test.

<details>
<summary><strong>Diagram · Process communication and format negotiation</strong></summary>

```mermaid
sequenceDiagram
    participant UI as PurePlayerPanel
    participant P as JhPurePlayer
    participant W as Loader
    participant D as Core Audio
    UI->>P: play(file, uid, policy)
    P->>W: prepare(pending)
    W->>D: configure and read back
    D-->>W: client layout + physical format
    W->>W: admit, decode, pack, seal
    W-->>P: loadFinished + wake
    P->>P: pending to active
    P->>D: start IOProc
    loop Device clock
        D->>P: request N frames
        P-->>D: cursor.fill
    end
    P-->>UI: state / ended / error
```

#### 2.1　A play request crosses the process boundary

CMake builds `PurePlayer.cpp` as a separate `JhPurePlayer` executable and copies it into `Contents/Helpers` in the application bundle. The host creates a local duplex connection with `socketpair`. `posix_spawn` maps one endpoint to the child’s standard input and output. The other endpoint sends newline-delimited JSON and receives status and waveform summaries. Full audio buffers stay in the helper. Window refreshes have no role in moving each audio block.

```cpp
// PurePlayerClient.h · reader thread
while (readMore(fd, pending)) {
    // A read may contain half a line or several complete messages.
    for (;;) {
        const auto end = pending.find('\n');
        if (end == std::string::npos) break;
        auto item = parseUtf8Json(pending.data(), end);
        pending.erase(0, end+1);
        if (item.isObject())
            juce::MessageManager::callAsync([callback,item] { callback(item); });
    }
}
postDisconnected();
```

The writer advances by the number of bytes actually accepted and retries on `EINTR`. The reader assembles bytes before decoding a complete UTF-8 line. A read can split a Chinese file name in the middle of a multibyte character without decoding half a character. `callAsync` hands display updates back to the JUCE message thread.

A `play` command with a file starts a load. A bare `play` resumes a prepared track. `pause` stops I/O and retains the position and image. `stop` cancels loading, joins the worker, closes the device and releases the image. That difference determines how much work the next Play command has to do.

#### 2.2　Resolve the output format before allocating storage

`inspectSource` returns the source representation, frame count and valid bit depth. Native PCM needs the device to accept the source clock. If the user permits automatic downsampling, the helper considers both device capabilities and the selected ceiling. Advertising 176.4 kHz PCM only establishes a possible carrier rate for DSD64. DoP also requires user confirmation or a recognised device profile and a qualified integer stream.

```cpp
// PurePlayer.cpp · prepare · DSD input
const bool confirmed = dopSetting > 0 ||
    (dopSetting == -1 && dop::recognized(deviceID(uid)));
if (!confirmed && !adaptive) return rejectUnconfirmedDop();
if (!adaptive && dopSetting > 0 && sourceMultiple > dopSetting)
    return rejectRateAboveCeiling();

const bool nativeDop = outputIsDop && sameNominalRate(sourceRate, outputRate);
if (nativeDop)          loadDopPayload();
else if (outputIsDop)   reconstructAndRemodulate();
else                    reconstructPcm();
```

The listing condenses the policy decision. Actual loading follows format verification and memory admission. `PureMedia.h` separates native DoP, reduced-rate DSD, DSD-to-PCM, native PCM and resampled PCM. In this chapter native DoP repacks existing bits, whereas Chapter 1’s modulator creates new ones. Status fields `sourceMode`, `outputMode`, `outputDsd` and `converted` describe the path that actually ran.

#### 2.3　Two Core Audio formats to verify

The application writes the **client / virtual format**. The driver communicates with the device using the **physical format**. A 24-bit source can occupy a 32-bit container. With four bytes per channel the stereo stride is eight bytes. Allocating six bytes on the strength of “24-bit” alone would misaddress every frame after the first.

| Setting | Action in the playback helper | Evidence |
|---|---|---|
| Core Audio Hog Mode | Request process ownership of the device | Read the hog PID and compare it with the helper PID. |
| Exclusive | Request exclusive playback through the same `acquireHog` path | Confirm ownership, clock, formats and buffer size. Shared playback also negotiates formats. |
| Non-mixable | Restrict physical candidates to `kAudioFormatFlagIsNonMixable` | Read back the physical flag. Ownership alone cannot satisfy the request. |

```cpp
// PureDevice.h · Device::configure + PurePlayer.cpp · prepare
if (exclusive || hogLock || nonmixableRequested || isDop)
    acquireHog();
selectInteger(rate, isDop, sourceBits, floatingSource, nonmixableRequested);
// Ordinary PCM may also try a precision-preserving float pair.
if (!readFormats() || !pcmLayout(client) ||
    !sameNominalRate(client.mSampleRate, rate) ||
    !sameNominalRate(physical.mSampleRate, rate))
    throw FormatMismatch{};
if (nonmixableRequested &&
    !(physical.mFormatFlags & kAudioFormatFlagIsNonMixable))
    throw NoNonMixableStream{};
```

Candidate ranking first counts how many endpoints lose source precision, then compares preferred physical and client representations. A wider container can win by preserving precision. A successful ownership request therefore still leaves a format decision to verify. In this backend Hog and Exclusive converge on the same OS ownership mechanism. Enabling both does not acquire a second lock.

</details>

<details>
<summary><strong>Track storage, memory budgeting and handoff</strong></summary>

#### 2.4　Budgeting a whole-track image

A five-minute recording at 44.1 kHz with an eight-byte stride needs `300 × 44100 × 8 = 105,840,000` bytes, about 100.94 MiB. Its compressed size on disk says little about that requirement. DSD reconstruction needs another stereo double workspace. The admission check also allows 32 MiB for conversion.

```cpp
// PureMemoryBudget.h · convert page counts to bytes
const auto capacity = s.installed / s.page;
const auto free = std::min(capacity, s.freePages);
const auto file = s.filePages - std::min(s.filePages, s.speculativePages);
const auto reclaim = s.underPressure ? 0 : std::min(s.inactivePages, file)/2;
const auto available = (free + std::min(capacity-free, reclaim)) * s.page;
const auto reserve = std::clamp<uint64_t>(available/4, 128*mib, 1024*mib);
const auto usable = available - std::min(available, reserve);
```

Mach already counts speculative pages among free pages. Adding them again inflates the budget. At normal memory pressure the estimate credits only half of the bounded reclaimable count. Under pressure or with uncertain pressure status it credits none. The last line prevents unsigned underflow. `imageSize` also checks `frames > UINT64_MAX / stride` before multiplying and guards the addition used for page alignment.

```cpp
// PureMedia.h · transition from writable staging to read-only playback
if (memoryCache) {
    mapAnonymousPrivate(bytes);
} else {
    mapPreallocatedTemporaryFile(bytes);
}
decodeAndPackIntoImage(destination);
if (memoryCache) {
    touchEveryPage(cancel);
    locked = mlock(address, length) == 0;
    if (!locked) lockErrno = errno;
}
if (mprotect(address, length, PROT_READ) != 0) throw ProtectionFailed{};
```

With RAM caching on, preloading absorbs decoding, packing and page-touch costs, reducing dependence on disk activity during playback. Only a successful `mlock` indicates locked pages. Failure is reported through `lockError`. With caching off, `mkstemp`, `unlink`, preallocation and a shared mapping create a disk-backed image. Both provide the same cursor interface. Accessing the disk-backed mapping can still fault pages in.

#### 2.5　Handing a prepared track to the device callback

`Prepared` groups source information, `Track`, `Device` and `Cursor`. The cursor points into the image and the device holds a callback context. Moving these resources together makes it clear which owner keeps the memory alive through the final callback.

```cpp
// Loader · publish a complete object or store the exception in loadError
auto p = std::make_unique<Prepared>();
prepare(*p, args, cancel);
pending = std::move(p);
loadFinished.store(true, std::memory_order_release);
signal.wake();

// Player::notifications · successful completion
if (loadFinished.exchange(false, std::memory_order_acq_rel)) {
    loader.join();
    if (loadError.isNotEmpty()) return reportFailure();
    active = std::move(pending);
    seekTo(pendingSeek);
    startOrWaitForClock();
}
```

With rate-change waiting enabled and a different physical clock, the player emits `prepared` and observes an approximately one-second deadline in the control loop. The wait happens before the device starts requesting samples. Once it starts, `Cursor::fill` claims contiguous ranges in device frames.

```cpp
// PureCursor.h · preamble, DoP marker repair and drain omitted here
auto first = cursor.load(std::memory_order_relaxed);
int64_t take;
do {
    take = std::min<int64_t>(requested, frames-first);
} while (!cursor.compare_exchange_weak(first, first+take,
                                       std::memory_order_relaxed));
if (take > 0)
    std::memcpy(dst, samples + size_t(first)*stride, size_t(take)*stride);
fillRemainderWithIdle(dst + size_t(take)*stride, requested-take);
```

Two guarantees matter here. `std::atomic` allows both threads to access a frame number safely. Separate atomic reads and writes would still leave a gap in which a seek could occur. `compare_exchange_weak` combines checking the old position with advancing it. On failure, C++ updates `first` with the current value. The weak operation can also fail spuriously, which is why the code retries in a loop.

`memory_order_relaxed` applies to the frame index alone. It cannot tell us whether the audio is ready. The `loadFinished` flag above publishes the result to the control thread before it starts the device. Shutdown stops the callback before releasing the image. Without that lifetime rule, even a correct frame number could point into freed memory.

</details>

<details>
<summary><strong>Seeking, DoP markers and end notification</strong></summary>

#### 2.6　Preserving DoP marker cadence across a seek

DoP stands for DSD over PCM. Each carrier word holds 16 bits of music per channel plus an 8-bit marker. A receiver recognises the continuing DSD stream by the sequence 0x05, 0xFA, 0x05, 0xFA. A seek changes the position in the music, but the sequence the receiver sees has to continue.

Suppose the device just received 0x05 and expects 0xFA. A seek happens to land on another 0x05 in the file. A plain copy would repeat a marker. `Cursor` takes the XOR difference of two idle frames already encoded in the destination layout. The resulting mask changes the marker and any associated sign-extension bits.

```cpp
// first is a source offset. phase describes the next frame on the wire.
if ((first & 1) != phase)
    for (size_t i = 0; i < copied; ++i)
        for (size_t b = 0; b < stride; ++b)
            dst[i*stride+b] ^= flip[b];
phase ^= unsigned(copied & 1);
```

Startup sends 32 idle DoP frames. A short PCM block gets zero padding. A short DoP block gets alternating idle frames. After `drainFrames` the callback signals completion once. The control loop checks the cursor again in case a seek moved playback back into the track at the end.

**Runnable · C++17.** Model a seek with a single 24-in-32 little-endian carrier word. The first assertion checks the marker and sign extension expected on the wire. The second checks the music bits. The third verifies that applying the mask again recovers the original word.

```cpp
#include <cstdint>
int main() {
    constexpr std::uint32_t evenIdle = 0x00056969u;
    constexpr std::uint32_t oddIdle  = 0xfffa6969u;
    constexpr auto flip = evenIdle ^ oddIdle;
    constexpr std::uint32_t source = 0x00051234u;
    constexpr auto wire = source ^ flip;
    static_assert((wire >> 16) == 0xfffau);
    static_assert((wire & 0xffffu) == (source & 0xffffu));
    static_assert((wire ^ flip) == source);
}
```

**Failure path and checks.** Device changes first signal failure. The control thread stops I/O before closing the device and releasing the image. Restoring a clock depends on ownership and whether the current rate still matches the one this session requested. This avoids undoing an intervening change. `pure_cursor.cpp` exercised consecutive 37- and 49-frame requests, padding, one-shot completion and a phase-changing seek. `pure_memory_budget.cpp` covered exact fits, one extra frame crossing a page, pressure and overflow.

</details>

[Next · 03 Mastering and plug-in hosting](#mastering)

<a id="mastering"></a>

## 03　Mastering and plug-in hosting

### Why might the first drum hit land in the wrong place?

Mastering is the final pass over a finished recording before release. One possible adjustment is to tame an unusually loud drum hit with a limiter plug-in. Some limiters look a few milliseconds ahead so they can turn the level down in time. To see what comes next, the limiter holds back a short stretch of audio. Its output arrives a little later than its input.

Imagine a drum hit at the very beginning of a recording. The signal passes through two plug-ins reporting delays of 128 and 1,536 frames. Together that is 1,664 frames, about 37.7 milliseconds at 44.1 kHz. **Saving the output from the very first frame would shift the whole song 37.7 milliseconds later.** Stopping at the original end time would also cut off the last 37.7 milliseconds.

Atelier Studio asks each active plug-in how much delay it adds. During export, the host lets the plug-ins run but skips the first 1,664 output frames. The first drum hit then lands at the start of the WAV file. Once the input runs out, the host feeds silence through the plug-ins long enough to recover the last part of the recording.

An offline pass processes up to 1,024 frames at a time. Skipping the entire first block leaves another `1,664 − 1,024 = 640` frames before the first drum hit. That leaves 384 frames of music to save from the second block.

| Plug-in output | Received | Skipped | Written |
|---|---:|---:|---:|
| First block | 1,024 | 1,024 | 0 |
| Second block | 1,024 | 640 | 384 |
| Third block | 1,024 | 0 | 1,024 |

```cpp
// Engine::exportMaster · raw counts frames processed, written counts frames saved.
const auto skip = std::clamp<int64_t>(delay - raw, 0, n);
const auto take = std::min<int64_t>(n - skip, frames - written);
if (take > 0) {
    // Start both channels at the first usable frame in this block.
    check(writer.append(L + skip, R + skip, int(take)));
    written += take;
}
raw += n;
```

**Listening comparisons need the same alignment.** Bypass lets you hear the original signal while checking what an effect changes. Switching to a version that is 37.7 milliseconds ahead can sound like a jump in the beat. The host delays the original by the same amount, then fades between the two. You hear the same drum hit in both versions. If a plug-in changes its latency during export, the original calculation no longer holds. The host stops that export and preserves the existing destination file.

**How to check.** Put a short pulse near each end of a test recording and run it through a plug-in that adds only delay. Check the file length and the positions of both pulses. A length check alone would miss a shifted recording.

<details>
<summary><strong>Diagram · Precision, latency compensation and bypass</strong></summary>

```mermaid
flowchart LR
    A["Source"] --> B["fill"]
    B --> C["Slot 1"]
    C --> D["Slot 2"]
    D --> E["Processed double block"]
    E --> F["Monitor and meters"]
    E --> G["Offline writer"]
    E --> H["Online capture FIFO"]
    H --> I["Writer thread"]
    G --> J["Temporary WAV"]
    I --> J
```

#### 3.1　Each insert owns its precision boundary and resources

`loadMasterAudio` brings material into Mastering. DSD reconstruction here retains double precision, unlike the regular DSD monitoring representation in Chapter 1. When source and processing clocks match, `Engine::Impl::fill` copies integer-indexed spans and zero-fills portions before or after the file. Plug-ins receive the block’s starting position in samples and seconds through `AudioPlayHead`.

A `Slot` can own an AU or VST3 instance, perform trim or route a hardware insert. The host sets the offline flag and precision, supplies rate and capacity, calls `prepareToPlay`, then reads latency. This order accommodates plug-ins that determine their delay only after receiving the processing rate.

```cpp
// Engine.cpp · Slot::prepare · native plug-in path
using Processor = juce::AudioProcessor;
plugin->setNonRealtime(offline);
plugin->setProcessingPrecision(plugin->supportsDoublePrecisionProcessing()
    ? Processor::doublePrecision : Processor::singlePrecision);
plugin->setRateAndBufferSizeDetails(rate, blockCapacity);
plugin->prepareToPlay(rate, blockCapacity);
latency = juce::jlimit(0, 16777216, plugin->getLatencySamples());
const int channels = std::max({2, plugin->getTotalNumInputChannels(),
                               plugin->getTotalNumOutputChannels()});
single.setSize(channels, blockCapacity);
dry.setSize(2, blockCapacity);
delay.setSize(2, std::max(1, latency));
delay.clear();
```

Capacity is the maximum supported block size. The view passed to the processor exposes only the current `n` frames. A final block of 23 frames therefore advances the plug-in by 23 frames. Clearing unused auxiliary channels keeps data from a previous call out of the current block.

```cpp
// Slot::process · double multibus view condensed
if (!enabled) return;
midi.clear();
if (plugin->getTotalNumInputChannels() == 0) data.clear(0, n);
if (plugin->isUsingDoublePrecision()) {
    auto view = makeDoubleView(data, multiBus, n);
    plugin->processBlock(view, midi);
    copyStereoBackIfNeeded(view, data, n);
} else {
    for (int ch = 0; ch < 2; ++ch)
        vDSP_vdpsp(data.getReadPointer(ch), 1, single.getWritePointer(ch), 1, n);
    for (int ch = 2; ch < single.getNumChannels(); ++ch) single.clear(ch, 0, n);
    juce::AudioBuffer<float> view(single.getArrayOfWritePointers(),
                                  single.getNumChannels(), n);
    plugin->processBlock(view, midi);
    for (int ch = 0; ch < 2; ++ch)
        vDSP_vspdp(single.getReadPointer(ch), 1, data.getWritePointer(ch), 1, n);
}
```

Only the single-precision boundary requires narrowing. Widening the result lets subsequent summation, gain and metering use doubles again. It cannot recover bits already discarded. Preparing scratch space up front also avoids allocating a new storage block for each single-precision call.

**Concurrency in the callback.** The mastering callback in `Engine::Impl` accesses an editable plug-in chain. It first tries `transportGate`. If ordinary monitoring cannot acquire it, the callback handles the transition and returns. The normal processing path still takes the engine lock. It checks every enabled plug-in’s latency before processing. A change clears the block and sets `latencyMismatch`. This route has different contention and deadline risks from Chapter 2’s memory copy. Profile plug-in time and lock waits separately.

#### 3.2　Why bypass needs a delayed dry path

Let the first insert receive `x[n]` and report latency `L`. Its dry path needs `x[n−L]` to align with the wet signal arriving now. Otherwise, during a transition, even a processor that adds only delay can produce comb filtering when the two time-shifted copies mix.

```cpp
// Slot::process · build the aligned dry path before processing, L > 0
const int held = std::min(n, L);
const int readFirst = std::min(held, L-pos);
const int writeAt = (pos+n-held) % L;
const int writeFirst = std::min(held, L-writeAt);
for (int c = 0; c < 2; ++c) {
    dry.copyFrom(c, 0,         delay, c, pos, readFirst);
    dry.copyFrom(c, readFirst, delay, c, 0,   held-readFirst);
    dry.copyFrom(c, held,      data,  c, 0,   n-held);
    delay.copyFrom(c, writeAt, data,  c, n-held, writeFirst);
    delay.copyFrom(c, 0,       data,  c, n-held+writeFirst, held-writeFirst);
}
pos = (pos+n) % L;
```

Shrink the delay to three frames and feed eight frames. The third `copyFrom` now has an obvious purpose. History supplies only three frames. The next five are already at the beginning of this input block. Only the last three need to survive. A sample-at-a-time ring gives the same result, while span copies move wrap checks out of the sample loop.

```text
history       a b c
input               0 1 2 3 4 5 6 7
aligned dry   a b c 0 1 2 3 4
next history                  5 6 7
```

```cpp
// After processing, blend is the fraction of dry signal.
const double target = (bypass || forcedBypass) ? 1.0 : 0.0;
const double step = 1.0 / std::max(1.0, rate * 0.010);
for (int i = 0; i < n; ++i) {
    blend += std::clamp(target-blend, -step, step);
    for (int ch = 0; ch < 2; ++ch)
        out[ch][i] = (1.0-blend)*wet[ch][i] + blend*dry[ch][i];
}
```

At 48 kHz a full transition takes about 480 frames. It spans several 128-frame blocks, so `blend` survives between calls. Both channels use the same step. Trim uses about 10 ms of gain smoothing too. On live pause, `FileInputTransition` shapes the file feed before it enters the chain, allowing effect tails to continue. Online capture and offline writing enforce their own output lengths.

</details>

<details>
<summary><strong>Asynchronous plug-in loading and hardware latency</strong></summary>

#### 3.3　Bypass, power and asynchronous instance lifetime

| Action | Instance | Timing consequence |
|---|---|---|
| Bypass | Keeps processing while the output fades to aligned dry audio | Retains latency |
| Bypass All | `forcedBypass` overlays the local bypass state | Releasing it preserves each local choice |
| Power Off | Saves state, detaches listeners and retires the instance | Pauses playback and recomputes latency across enabled slots |
| Power On | Creates asynchronously, restores state and prepares again | Rebuilds timing before playback resumes |

Consider switching an insert on and immediately off while its instance is loading. Creation may succeed after the request has expired. `setEnabledAsync` captures a slot ID and generation at the start and looks up the slot again at completion. A list index can change and a pointer saved at launch could already be invalid.

```cpp
// Engine::setEnabledAsync · resolve under the graph lock and notify the UI afterward
if (lifetime.expired()) return;
auto result = [&]() -> juce::Result {
    const juce::ScopedLock guard(impl->lock);
    auto* slot = findById(id);
    if (isBusy() || !slot || slot->powerGeneration != generation)
        return juce::Result::fail("Stale power-on request");
    if (!instance || !configureStereoInsert(*instance))
        return juce::Result::fail("Cannot prepare stereo insert");
    restorePluginState(*instance, slot->parkedState);
    attachAndPrepare(*slot, std::move(instance));
    ++impl->scanRevision;
    return juce::Result::ok();
}();
completion(result);
```

Powering down an existing instance requires the editor to close first. After moving the instance out of the graph, the host suspends it, disconnects its playhead, releases resources and destroys it outside the graph lock. This limits time under the lock and separates third-party teardown from the active graph.

#### 3.4　Measuring a hardware round trip

A hardware slot sends one stereo pair to an external device and reads the processed signal from two inputs. Send, return and wet controls are smoothed separately. Mid/side routing sends `(L+R)/√2` and `(L−R)/√2` and uses the same orthogonal transform on return. The remaining delay includes the interface buffers, driver and external processor.

`Engine::pingHardwareIO` transmits a probe and captures the return in the callback. A worker computes normalised cross-correlation after capture. It centres the reference and builds prefix sums of the captured samples and their squares. Each candidate delay needs a new dot product, but the window energy is available in constant time.

```cpp
// PingAnalysis.h · n is the probe length
for (int lag = minLag; lag <= maxLag; ++lag) {
    const double sum = sums[lag+n] - sums[lag];
    const double energy = squares[lag+n] - squares[lag] - sum*sum/n;
    if (energy < 1e-14) continue;
    double dot = 0;
    vDSP_dotprD(ref, 1, capture+lag, 1, &dot, n);
    const double r = dot / std::sqrt(refEnergy * energy);
    if (std::abs(r) > std::abs(best.r)) best = {lag, r};
}
```

Ranking by absolute correlation permits polarity inversion. Acceptance requires a magnitude of at least 0.5 and a return peak from 0.0001 up to but excluding 0.999. A stereo discrepancy greater than the larger of 32 frames and roughly 1 ms rejects the update. Otherwise the longer side wins. Compensation uses a positive explicit measurement when available, falls back to driver latency, adds the user offset and clamps at zero.

</details>

<details>
<summary><strong>Scan invalidation and online and offline export</strong></summary>

#### 3.5　Two revision counters for one scan

A user can change a threshold in a native editor during a scan. Restoring the old snapshot could overwrite the edit. Publishing the old loudness reading could mislead the next adjustment. `pluginEdits` protects the settings of an individual plug-in. `scanRevision` determines whether measurements still describe the entire chain.

```cpp
// Engine::scanMaster · at scan entry
result.graphRevision = masterScanRevision();
for (auto& s : slots)
    if (s->plugin) saveState(*s, s->pluginEdits.load());

// Restore destructor · also reached on cancellation and early return
for (auto& saved : savedStates)
    if (saved.slot->pluginEdits.load() == saved.editCount)
        restoreSnapshot(saved);
prepareAndPrime(savedPosition, savedPlaying);

// MainComponent · decide whether to publish at completion
if (pendingScanRevision == engine.masterScanRevision())
    displayReading(pendingScan);
```

Plug-in notifications include noise. A read-only meter update with JUCE category 2 in the upper 16 bits does not invalidate a full-track scan. Programme changes, latency changes and writable parameter edits do. A scoped flag suppresses notifications caused by the host restoring its own snapshot.

The meter itself needs temporal context. `MeterState` estimates true peak with four successive 2× oversampling stages and accumulates K-weighted energy in 100 ms hops. Integrated loudness first excludes windows below −70 LUFS, then derives a relative gate at 0.1 times the surviving mean energy. Averaging linear energies before converting to LUFS avoids taking arithmetic means of decibel readings. `LiveMeterWorker` handles live analysis off the main processing path.

#### 3.6　Putting the first valid sample at WAV frame zero

Return to the 1,664-frame delay. With 1,024-frame offline blocks, the first block lies entirely in warm-up. The second still has 640 frames of warm-up, leaving 384 to write. Zero input after the source ends allows the last valid samples to travel through the chain.

```cpp
// Engine::exportMaster · raw counts processed frames, written counts delivered frames
int64_t raw = 0, written = 0;
while (written < frames && !cancel.load()) {
    const int n = int(std::min<int64_t>(1024, frames + delay - raw));
    if (n <= 0) break;
    fill(n);
    process(n);
    if (latencyMismatch) return failLatencyChange();
    const auto skip = std::max<int64_t>(0, delay-raw);
    const auto count = std::min(std::max<int64_t>(0, n-skip), frames-written);
    if (count > 0) {
        check(writer.append(L+skip, R+skip, int(count)));
        written += count;
    }
    raw += n;
}
```

**Runnable · Python 3.** Express the timeline as half-open intervals and verify that the output has exactly the requested length. A 2,500-frame file also exercises a short final call.

```python
def written_spans(length, delay, block):
    end = length + delay
    for pos in range(0, end, block):
        yield max(0, min(pos + block, end) - max(pos, delay))

assert list(written_spans(2500, 1664, 1024)) == [0, 384, 1024, 1024, 68]
for latency in (0, 1, 127, 128, 129, 1664):
    for size in (1, 127, 128, 1024):
        assert sum(written_spans(2500, latency, size)) == 2500
```

The device clock drives online export. Enabled external hardware requires this route and the device rate must match the source. The callback queues only the valid interval after latency compensation. A writer thread drains up to 4,096 frames at a time. Both sides can receive two spans when a FIFO operation wraps. An overrun aborts the capture, as does five seconds without progress.

```cpp
// Callback publishes a complete range. Abort on shortage to avoid dropped frames.
fifo.prepareToWrite(count, a, na, b, nb);
if (na + nb < count) {
    recordOverrun = true;
    recording = false;
    recordFinished = true;
    return;
}
for (int ch = 0; ch < 2; ++ch) {
    fifoData.copyFrom(ch, a, block, ch, begin, na);
    if (nb) fifoData.copyFrom(ch, b, block, ch, begin + na, nb);
}
fifo.finishedWrite(count);
```

Both paths reach `PcmWriter`. It calls Chapter 1’s quantiser, writes interleaved little-endian 16- or 24-bit PCM to a temporary WAV and patches lengths at finalisation. Cancellation, a latency change, an online device change or a quantisation overload prevents replacement. Delay compensation recovers displaced samples. An additional reverb tail requires a separate `tailSeconds` value, which the current main window sets to zero.

**Regression entry points.** `master_latency_edges_v002.cpp` targets delay and block boundaries, `master_precision_dec05.cpp` follows precision changes, and `master_scan_revision.cpp` checks native notifications. They isolate position, representation and result lifetime. A check that merely finds a WAV on disk would miss all three.

</details>

[Next · 04 Application shell and desktop interaction](#shell)

<a id="shell"></a>

## 04　Application shell and desktop interaction

### Why does the music continue when you open Settings?

The application shell includes the main window, pages, buttons, plug-in editors and keyboard shortcuts. It also routes actions to the right audio module. Imagine you are 1 minute 12 seconds into a song and open Settings to check which device is driving your headphones. Looking up a device name should leave the song playing.

A rule that hands the audio device to whichever page is visible would force the player to release it as soon as Settings appeared. The main window therefore tracks **which page is visible** and **which module is feeding the device** separately.

| Action | Visible page | Device user |
|---|---|---|
| Start a song | Pure Playback | The playback helper supplies the music. |
| Open Settings | Settings | The helper keeps playing. The format is visible but locked. |
| Return to the player | Pure Playback | The same helper continues at the current position. |
| Pause and switch to Mastering | Mastering | The helper releases the device before the mastering engine reopens it. |

This excerpt handles the second row. `tab` is the current page and `which` is the requested page. The project uses 3 for Pure Playback and 2 for Settings. `pureHeldOnSettings` records whether the helper still owns the device behind Settings.

```cpp
// MainComponent::showTab
if (tab == 3 && which == 2) {
    if (purePlayer.isPlaying()) {
        pureHeldOnSettings = true; // Keep the helper and track alive.
        tab = 2;                   // Change the visible page.
        startTimerHz(60);          // Refresh the UI. Audio has its own clock.
    } else {
        leavePurePaused(2);        // Paused. Save the position and release the device.
    }
}
```

The last row requires an actual handoff. The host remembers the track and pause position, waits for the playback helper to exit, then locates the device by its unique identifier (UID). This distinguishes devices with identical display names. Clicking another page during the handoff cannot start a second handoff.

**How to check.** Open Settings at 1:12, spend about five seconds there and return. The music should continue and the progress bar should be near 1:17. Now pause and switch to Mastering. Check that the correct device reopens exactly once.

<details>
<summary><strong>Diagram · Window layout, keyboard focus and shortcuts</strong></summary>

```mermaid
flowchart TD
    A["Application"] --> W["MainWindow"]
    W --> M["MainComponent"]
    M --> E["Engine · Mastering"]
    M --> R["Render worker · Upsampling"]
    M --> P["PurePlayerPanel"]
    P --> C["PurePlayerClient"]
    C -->|JSON| H["JhPurePlayer"]
    M --> S["Settings · device profiles"]
    M --> V["PluginWindow"]
    V --> N["MacEditorHost.mm · AppKit"]
```

#### 4.1　Who owns the window, the controls and the page?

`Application` owns a `std::unique_ptr<MainWindow>`. The window takes ownership of `MainComponent` through `setContentOwned`. This component keeps the controls, audio engine, pure playback panel and job state alive. Most page changes adjust visibility and layout, preserving open files and plug-ins across navigation.

```cpp
// Main.cpp · four buttons converge on the same entry point
masterTab.onClick   = [this] { showTab(0); };
upTab.onClick       = [this] { showTab(1); };
settingsTab.onClick = [this] { showTab(2); };
pureTab.onClick     = [this] { showTab(3); };

// Once the switch is accepted, update the visible control groups.
for (auto* c : masterOnly)   c->setVisible(tab == 0);
for (auto* c : upOnly)       c->setVisible(tab == 1);
for (auto* c : settingsOnly) c->setVisible(tab == 2);
purePlayer.setVisible(tab == 3);
updateEnabled();
resized();
repaint();
```

`paint` draws the page and its panels. `resized` assigns rectangles to controls. `updateEnabled` decides which commands are available. Displaying the device name, allowing navigation into Settings and permitting a rate change are three separate decisions.

#### 4.2　Where do the meters go when a label wraps?

`Language.h` keeps Simplified Chinese and English together at the call site. Project-specific text conversion supplies Traditional Chinese. The layout challenge is a four-toggle device panel. An English label can wrap onto another line. Fixed heights let the label collide with the meters below. Unbounded width would crowd controls on the left.

```cpp
// MainComponent::masterColumnWidth + resized
const int ceiling = std::max(324, std::min(getWidth()/2, getWidth()-680));
const int width = std::clamp(widestToggle + 34, 324, ceiling);
const int span = std::max(80, std::max(140, width-38) - toggleTextLeft(24) - 2);
int togglesHeight = 0;
for (auto* t : deviceToggles) {
    const auto text = t->getButtonText();
    const auto wrapped = wrapToggleLabel(text, 24, span);
    togglesHeight += toggleHeightForLabel(text, 24, span)
                   + (wrapped.lines.size() > 1 ? 4 : 8);
}
```

First bound the right column. Then measure each row at its available text width and move the content below by the accumulated height. Drawing and layout share the label metrics. Switching language and dragging a window edge can therefore reuse the same layout pass.

A plug-in window adds resizing in the opposite direction. A third-party editor can request a new size. `PluginChrome` responds to `childBoundsChanged` by adding the header height and resizing the container. A host-driven resize can trigger the same notification. A scoped flag breaks that loop.

```cpp
void resized() override {
    const juce::ScopedValueSetter<bool> guard(inLayout, true);
    auto bounds = getLocalBounds();
    layoutToolbar(bounds.removeFromTop(headerHeight));
    body->setBounds(bounds);
}
void childBoundsChanged(juce::Component* child) override {
    if (child == body.get() && !inLayout)
        setSize(body->getWidth(), body->getHeight() + headerHeight);
}
```

#### 4.3　One Space key, three transports

A plug-in editor can have its own native window, so the main JUCE component may lack focus. `MacEditorHost.mm` bridges an AppKit local event monitor to C++ through Objective-C++. It excludes modified keystrokes and checks for `NSTextView`, `NSTextField` and responders with marked text before dispatch. Users can type a preset name containing spaces or press Space to replay after adjusting a knob.

```objective-c++
// MacEditorHost.mm · final event forwarding step
NSWindow* window = event.window ?: NSApp.keyWindow;
NSResponder* first = window.firstResponder;
if ([first isKindOfClass:[NSTextView class]] ||
    [first isKindOfClass:[NSTextField class]]) return event;
const bool press = event.type == NSEventTypeKeyDown && !event.isARepeat;
return dispatch((void*)window, press) ? nil : event;
```

```cpp
// Main.cpp · check window ownership and focus in JUCE
if (loadingTemplate || modalOpen() || tab == 2) return false;
if (!belongsToStudio(window) || editingTextIn(window)) return false;
if (press) handleTransportSpace();
return true;

void handleTransportSpace() {
    if (tab == 3) { purePlayer.toggle(); return; }
    if (tab == 1) { handleAuditionSpace(); return; }
    if (tab == 0 && playButton.isEnabled()) playButton.onClick();
}
```

When `dispatch` consumes the event, AppKit receives `nil`, preventing a second default action. Holding Space does not repeatedly toggle playback. The `SpaceMonitor` destructor removes the monitor. A separate mouse path restores visible editors in their previous stacking order before giving focus to the selected plug-in.

The current page also interprets dropped folders. Pure Playback hands paths to `PurePlaylist.h`. The scanner skips hidden files, avoids following symlinks, sorts naturally, deduplicates canonical paths and delivers batches of 32. The final batch includes an unreadable-file count. `Track 2` precedes `Track 10`. Cancellation stops delivery of the outstanding batch.

</details>

<details>
<summary><strong>Page transitions, device handoff and jobs</strong></summary>

#### 4.4　Who owns the device while Settings is visible?

Suppose playback reaches 1:12 and the user opens Settings. `tab` changes to 2. `pureHeldOnSettings` records that Pure Playback still owns the device. The main timer resumes updating meters, while controls that could change the output stay locked. Returning to Pure Playback reuses the same process and cursor.

| Current state and request | Action in `showTab` or `timerCallback` | Observable result |
|---|---|---|
| Mastering playing → Upsampling | `switchBlockReason` returns a reason | Audio continues. The user is prompted to pause or stop. |
| Pure Playback running → Settings | Keep the helper and set `pureHeldOnSettings` | The track continues. Audio settings are read-only. |
| Track stops in Settings | Timer calls `leavePurePaused(2)` | Settings become editable after handoff. |
| Paused Pure Playback → Mastering | Remember position, close the helper asynchronously, restore the engine | The track and position survive. Master monitoring renegotiates its clock. |

```cpp
// MainComponent · visible page and resource owner can differ
bool audioSettingsLocked() const {
    return routingBusy.load() || busy.load() || engine.isPlaying()
        || purePlayer.isPlaying() || pureHeldOnSettings;
}
```

On entry to Pure Playback, the host saves the output preferences and UID, releases the active non-mixable stream and relinquishes its hog request. `Engine::parkForPurePlayback` saves the device setup, removes the callback, closes the device and waits for the meter worker to become idle. The helper from Chapter 2 can now acquire the same device.

```cpp
// leavePurePaused · handoff back to the studio engine
rememberPurePosition();
routingBusy = true;
const auto safe = juce::Component::SafePointer<MainComponent>(this);
purePlayer.deactivateAsync([safe] {
    if (!safe) return;  // The main window may have closed.
    auto r = safe->engine.restoreAfterPurePlayback(safe->pureBufferChoice());
    safe->refreshDeviceCapabilities();
    safe->applyOwnership(true);
    safe->routingBusy = false;
    if (r.wasOk()) safe->negotiateVisibleMonitor();
    else safe->showRestoreError(r);
    safe->updateEnabled();
});
```

Consider a double navigation. The user returns to Upsampling from Settings and clicks Mastering before the helper has exited. `showTab` returns immediately while `routingBusy` is set, allowing only the first request to initiate a handoff. `timerCallback` also skips device refresh during that interval.

One line is easy to misplace. The handoff flag must clear before `ensureUpsamplingMonitorRate` runs on return to Upsampling. Otherwise its own guard sees `routingBusy` and rejects the clock request needed to finish the handoff. `SafePointer` answers whether the component still exists. The result of `restoreAfterPurePlayback` answers whether device restoration succeeded.

**Runnable · C++17.** Remove the controls and keep the five inputs to `audioSettingsLocked`. The assertions cover playback, the held Settings view, handoff and restored idle state. They test the UI predicate. Actual device release must be observed through Core Audio and process events.

```cpp
struct Activity {
    bool routing, job, mastering, pure, heldOnSettings;
    constexpr bool locked() const {
        return routing || job || mastering || pure || heldOnSettings;
    }
};
int main() {
    static_assert( Activity{false, false, false, true,  false}.locked());
    static_assert( Activity{false, false, false, false, true }.locked());
    static_assert( Activity{true,  false, false, false, false}.locked());
    static_assert(!Activity{false, false, false, false, false}.locked());
}
```

#### 4.5　From clicking Export to displaying completion

`startRender` reads the current selections on the message thread. Upsampling captures the source, destination, options and file identity by value. Mastering assembles `MasterExportOptions`. The window can continue painting while the worker runs. The UI reads progress, status text and a completion flag.

```cpp
// Main.cpp · publish the result from the worker
void finishJob(bool ok, const juce::String& message) {
    success = ok;
    {
        std::lock_guard<std::mutex> lock(messageMutex);
        jobMessage = message;
    }
    jobDone = true;
}

// timerCallback · join before consuming the complete result on the UI thread
if (jobDone) {
    if (worker.joinable()) worker.join();
    busy = false;
    jobDone = false;
    if (pendingClearTab >= 0)
        clearModule(std::exchange(pendingClearTab, -1));
    else
        presentCompletedJob();
}
```

Cancel requests a stop. The worker checks `cancel` while reading, building tables, processing blocks or waiting for the device, and releases temporary resources as it exits. If the user clears a workspace during cancellation, `pendingClearTab` defers the clear until the thread has exited. This keeps a late result from repopulating a workspace that has just been cleared.

This completion boundary explains why a progress bar reaching 100% need not imply a usable file yet. Chapter 1’s online conversion still has device drain, metering and finalisation. Chapter 3’s writer has to patch the WAV lengths and replace the destination. `sendToPlayer` checks that the application is idle and the file exists, then hands it to Pure Playback only if `showTab(3)` actually succeeds.

</details>

<details>
<summary><strong>Preferences, template restoration and profiling</strong></summary>

#### 4.6　What follows the device and what follows the project?

| Stored object | Key fields | Behaviour on reopening |
|---|---|---|
| `AtelierPreferences` | Language, output UID, control choices, algorithm IDs and device policies | Restore UI preferences and query current hardware. |
| `AtelierSession` | Source path, plug-in descriptions, state, order and bypass | Rebuild the chain with the original material. |
| `AtelierMasterTemplate` | Rack and export choices without a source path | Apply the same processing setup to different material. |

A menu position is a poor persistence key. `SelectionCatalog.h` holds engine IDs. JUCE reserves ComboBox ID zero for no selection, so the UI uses `id + 1`. NS16 has DSP ID 10 and UI ID 11 even though it now appears third. If a saved selection refers to an older algorithm outside the active set, `AlgorithmMenu.h` appends that single legacy item for restoration.

```cpp
for (const int id : active)
    box.addItem(names.at(id), id+1);
if (valid(saved) && !contains(active, saved))
    box.addItem(names.at(saved)+legacySuffix, saved+1);
box.setSelectedId(saved+1, juce::dontSendNotification);
const int engineId = box.getSelectedId()-1;
```

Restoring a template also requires live instances. The descriptions and Base64 state blocks in XML specify what to construct. Some Audio Units must be created asynchronously. If plug-in six fails, the user still needs the working rack. `PendingRack` owns candidate slots separately and advances one instance at a time.

```cpp
// Engine::Impl::restoreNext · condensed asynchronous continuation
if (busy || next->request != templateRequest) return cancelRestore();
index = nextEnabledNativeSlot(*next, index);
if (index == next->slots.size()) {
    if (!validateRoutesAndDisjointChannels(*next)) return rejectRack();
    closeOldEditors();
    installRack(*next, positionSeconds.load());
    return;
}
createAsync(next->slots[index]->description,
    [this, weak, next, index](auto instance, auto error) {
        if (weak.expired()) return;
        auto r = attachRestoredInstance(*next->slots[index], std::move(instance), error);
        if (r.failed()) return report(r);
        restoreNext(next, index+1);
    });
```

The request number rejects a superseded template. The weak reference prevents installation after host destruction. The final check looks for overlapping send or return channels across hardware inserts before closing old editors and installing the rack. Compared with the single-slot operation in Chapter 3, the unit of replacement is now the entire configuration.

#### 4.7　Using CPU readings to investigate an interruption

Each workspace has a different deadline. `ThreadScheduling.h` requests service classes only for application-created auxiliary threads. The live upsampling producer and online mastering writer request `USER_INTERACTIVE`. Meter workers request `USER_INITIATED` with relative priority −4. Core Audio manages its own callbacks. Interpolation and filter-table work can split across a user-initiated GCD queue through `dispatch_apply_f`.

```cpp
// DSP.cpp · benchmarkAudio · divide audio duration by compute time
const double average = testedSeconds / std::max(1e-9, processingSeconds);
const double worst = worstBlockAudioSeconds / std::max(1e-9, worstBlockSeconds);
const bool realtimeCapable = average >= 1.30 && worst >= 1.15;
```

A ten-second excerpt generated in six seconds averages 1.67×. If one block represents 20 ms of audio and takes 19 ms to produce, its speed is only 1.05×. The average is fast enough, yet this run fails the margin test. On a normal start the PCM output in `StreamMonitor.h` primes to the smaller of half the queue and roughly a quarter second of audio. An unexpected underrun during playback signals failure.

`CoreWorkTimer` uses thread CPU time and samples a core number on entry and exit. If those core numbers differ, elapsed time is divided between them. A thread-local guard prevents nested timers from double counting. The panel estimates where work ran. It cannot reconstruct every scheduling migration between samples. Investigating a dropout means reading these figures alongside worst-block time, FIFO state and the device clock.

Benchmark records also need a precise identity. `BenchmarkProfile::cellKey` starts with the source rate and filter ID. PCM adds the destination clock, depth and dither. DSD adds the multiplier and modulator selection. A 32-bit floating-point destination normalises the dither key to zero so an inactive setting cannot create duplicate results. `BenchmarkHistory::platform` combines the CPU model and OS name to distinguish measurement environments.

</details>

<details>
<summary><strong>Tracing an export through playback</strong></summary>

#### 4.8　One operation across all four chapters

A single recording can exercise the entire application. Export a WAV through a mastering insert with known latency and preserve the source length. Convert that WAV to 192 kHz, send it to Pure Playback, open Settings and return to Mastering. At each step there is a concrete result to inspect and a point at which a stale result can be rejected.

| Checkpoint | Expected evidence | First place to inspect |
|---|---|---|
| Master export | Correct first valid sample and target frame count | `raw`, `written`, `latencyMismatch` |
| Conversion complete | Identity matches, final quantisation succeeded and the output was committed | `ProgramPendingOutput`, `RenderResult` |
| Pure Playback start | Actual clock and stride agree with the image | `client`, `physical`, `converted`, `lockedBytes` |
| Open Settings | Position advances with device edits locked | `pureHeldOnSettings`, `audioSettingsLocked` |
| Pause and hand back | Restore the original UID after the helper exits and check buffer and monitor clock | `deactivateAsync`, `restoreAfterPurePlayback` |

This sequence also narrows a fault. If the WAV starts correctly but Pure Playback shows the wrong position, check the device frame rate and cursor conversion first. If the failure only occurs on return from Settings, follow `pureHeldOnSettings` and `routingBusy` through the handoff. Those observations identify the responsible module before a sample-by-sample investigation is necessary.

</details>

[Back to overview](#overview)
