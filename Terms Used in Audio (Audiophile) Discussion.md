<p align="center">
  <a href="Engineering Reference.md">Back to Engineering Reference</a> ·
  <a href="Engineering Reference (中文).md">返回中文技术概况</a>
</p>
<p align="center">
  <a href="README.md">Back to README</a> ·
  <a href="README (中文).md">返回中文 README</a>
</p>

# Terms Used in Audio (Audiophile) Discussion

This guide explains the audio terms used in Atelier Studio’s product and engineering documents. It is written for readers who may be familiar with music playback but have not studied digital signal processing. Each section explains the problem a technique solves, what the algorithm changes, and why the choice matters in a complete playback chain.

## 1. From a recorded waveform to a DAC

A microphone converts air pressure into a changing electrical voltage. An analogue to digital converter measures that voltage at regular time intervals and stores numbers. Those numbers are digital audio samples. A player reads the samples, optionally changes their sample rate or format, and sends a new sequence of numbers to a **DAC**, short for **Digital-to-Analog Converter**.

The DAC does the final digital to analogue conversion. It turns the sequence of numbers into a changing analogue voltage that an amplifier can use to drive headphones or speakers. A DAC may be inside a computer, USB interface, network player, amplifier, or active speaker. In every case, software decisions made before the DAC determine which digital sequence reaches it.

```mermaid
flowchart LR
  A[Recording or audio file] --> B[PCM or DSD samples]
  B --> C[Player and processing plan]
  C --> D[Optional filter, rate conversion, dither, or modulator]
  D --> E[Digital interface]
  E --> F[DAC: digital to analogue conversion]
  F --> G[Analogue filter and amplifier]
  G --> H[Headphones or loudspeakers]
```

A bit-perfect check can compare the numbers before and after a path. It cannot describe the DAC’s analogue stage, the timing of buffer delivery, CPU scheduling, or whether the device accepted the format the application requested. Those are separate engineering questions.

## 2. PCM and DSD are different signal representations

### PCM

**PCM**, or Pulse-Code Modulation, stores a multi-bit level for every sample position. At 44.1 kHz, the system stores 44,100 level values per channel each second. At 24-bit depth, each stored value has a much finer level grid than a 16-bit value. PCM is the representation used by most WAV, AIFF, FLAC, and many other files.

PCM is convenient for general processing because addition, multiplication, filtering, mixing, and metering operate directly on numerical sample values. A PCM sample can represent many amplitudes at one time position.

### DSD

**DSD**, or Direct Stream Digital, stores a one-bit stream at a much higher rate. Each bit has two states. The signal level is represented over a run of bits by the balance, or density, of ones and zeros after filtering. A feedback modulator decides the next bit from the input and its previous error state. The modulator pushes much of the quantisation noise toward ultrasonic frequencies.

DSD is therefore not “PCM with fewer bits”. It is a different feedback representation with a different noise spectrum, filtering requirement, transport format, and conversion path.

```mermaid
flowchart TB
  subgraph PCM[PCM: a level at each sample time]
    P1[+0.20] --> P2[+0.65] --> P3[+0.10] --> P4[-0.45]
  end
  subgraph DSD[DSD: a fast one-bit feedback stream]
    D1[1] --> D2[1] --> D3[0] --> D4[1] --> D5[0] --> D6[0] --> D7[1] --> D8[0]
  end
```

The PCM values in the drawing are illustrative level numbers. The DSD bits are illustrative only and do not show a real DSD64, DSD128, or DSD256 rate. In a real DSD stream, the bit clock is many times faster than a PCM audio sample clock. A low-pass filter observes the average behaviour of the bit stream.

| Property | PCM | DSD |
| --- | --- | --- |
| Value at one time position | Multi-bit amplitude | One bit with two states |
| How level is represented | Direct numerical level | Density of bits over time |
| Main processing style | Arithmetic and multi-bit filtering | Feedback modulation and noise shaping |
| Typical conversion concern | Reconstruction, anti-aliasing, quantisation | Modulator stability and ultrasonic noise |

Neither representation is automatically superior in every system. The recording, conversion algorithm, DAC architecture, analogue filtering, and playback conditions all matter.

## 3. Why a filter is needed

A digital filter is a defined mathematical operation that keeps some frequency components, reduces others, or changes their phase relationship. It is needed whenever a digital system changes sample rate, changes the allowed bandwidth, or must prevent unwanted components from entering a later stage.

A sampled signal has a maximum representable frequency equal to half its sample rate. This is the Nyquist frequency. When a signal is downsampled, frequencies above the new Nyquist limit must be removed before the samples are discarded. Otherwise those frequencies fold into lower frequencies as aliasing. Once aliasing has occurred, a later filter cannot identify and remove the false lower-frequency components.

When a signal is upsampled, new sample positions must be calculated between existing samples. A reconstruction filter defines the continuous, band-limited signal represented by the old samples and evaluates it at the new positions. It does not invent a recording detail that was never captured. It creates a mathematically consistent higher-rate representation.

```mermaid
flowchart LR
  A[Original samples] --> B[Reconstruction or anti-alias filter]
  B --> C[New sample positions]
  C --> D[Higher-rate PCM]
```

Filters also have a phase response. The magnitude response describes how much each frequency is attenuated. The phase response describes when each frequency component appears relative to the others. Two filters can have nearly the same frequency magnitude response and still place transient energy differently in time.

## 4. Atelier Studio’s PCM Filters

Atelier Studio exposes a small set of filters with clear design directions. This keeps the user’s choice understandable while leaving coefficient preparation and validation inside the program.

### Linear phase

A linear-phase filter gives all frequency components the same group delay. Its impulse response is symmetrical around the centre. The symmetry preserves the relative timing of frequency components, but the impulse response extends on both sides of the main peak. A transient can therefore have energy before the main peak, commonly called pre-ringing.

### Minimum phase

A minimum-phase filter moves more of the impulse response after the main peak. It does not have the same pre-ringing pattern as a symmetrical linear-phase filter, but its frequency components do not share the same phase delay. The choice is a different time and phase trade-off, not a simple quality ranking.

### Intermediate phase

Atelier Studio’s Intermediate phase profiles interpolate between the linear-phase and minimum-phase phase responses while keeping the magnitude response as consistent as possible. The values `0.25`, `0.50`, and `0.75` are interpolation positions. They are not volume, sample rate, or bandwidth settings.

- `0.25` is closer to Linear phase.
- `0.50` is a middle position.
- `0.75` is closer to Minimum phase.

### Studio 4096 and Studio 8192

The number is the filter length in taps. A longer filter can make a narrower transition band and provide more frequency selectivity, at the cost of more coefficient memory, preparation time, CPU work, and potentially more latency. A shorter filter has a lighter cost and a shorter impulse response. The correct choice depends on the conversion ratio, material, hardware budget, and the listener’s preference.

Atelier Studio prepares a polyphase table. Each branch represents a fractional sample position. The runtime loop selects a branch and performs a dot product with neighbouring input samples. Each branch is DC-normalised so a constant input level does not change merely because the fractional position changed. If the input and output rates match, the resampling kernel is bypassed.

## 5. Quantisation and why Dither was invented

A digital word has a finite number of levels. When a high-precision calculation is stored at a lower bit depth, the exact result is rounded to the nearest available level. The difference between the exact value and the rounded value is quantisation error.

Without Dither, quantisation error can be correlated with the signal. On a very quiet tone or a fade, the error can repeat in a structured pattern. That pattern can be heard or measured as distortion, low-level harmonics, or gritty modulation. Simply making the word longer reduces the error size, but it does not change the mechanism when a reduction is required.

Dither was introduced to add a very small, controlled random signal before quantisation. The random signal decorrelates the rounding error from the programme material. The trade-off is a small noise floor in exchange for less deterministic distortion. Dither does not restore lost resolution and does not increase the sample rate.

### TPDF Dither

TPDF means triangular probability density function. It is formed by combining two independent uniform random values. Its distribution is selected because it reliably breaks up first-order correlation between a signal and the quantisation error over the normal PCM quantisation range. TPDF is a noise addition step, not a sample-rate filter.

### Noise shaping

Noise shaping feeds part of the previous quantisation error back into the quantiser. The feedback changes the error spectrum. A well-designed shaper can reduce noise in the audible band and place more of it at higher frequencies where later analogue filtering attenuates it. Higher order feedback gives more shaping freedom but requires more stability and headroom control.

### Why Dither may appear in an upsampling path

Upsampling itself does not require Dither when the output remains at the same or a higher internal precision. Dither becomes relevant when the conversion path quantises to a finite PCM output depth, for example when a 64-bit or double-precision intermediate is written as 16-bit or 24-bit PCM. An upsampling application may also include Dither because its final stage combines sample-rate conversion with a chosen output word length.

The filter calculates new sample positions. Quantisation then rounds those results to the output bit depth. These are separate operations. A filter cannot solve quantisation distortion, and Dither cannot solve aliasing. Atelier Studio keeps PCM Dither choices separate from PCM Filter choices for that reason.

Atelier Studio exposes `None`, `TPDF`, `NS16 / Adaptive (TPDF)`, and `NS1 / No dither`. `Adaptive` selects an NS16 coefficient set matched to the output sample rate. It does not listen to the music and change the sound according to the current song. DSD’s one-bit modulator has its own noise-shaping path, so PCM Dither settings do not directly apply to DSD output.

## 6. Delta-Sigma DACs and internal upsampling

A Delta-Sigma DAC commonly receives PCM, interpolates it to a much higher internal rate, and then uses a low-bit conversion stage with feedback. The high internal rate gives the modulator more time positions in which to represent the waveform. Noise shaping moves much of the modulator’s quantisation noise out of the audio band. The analogue output stage then removes much of that ultrasonic energy.

```mermaid
flowchart LR
  A[PCM input] --> B[DAC digital interpolation filter]
  B --> C[High-rate multi-bit signal]
  C --> D[Delta-Sigma feedback modulator]
  D --> E[High-rate low-bit stream]
  E --> F[Analogue reconstruction filter]
  F --> G[Analogue output]
```

The exact chip architecture varies. Some DACs use multi-bit internal converters, several selectable digital filters, or separate paths for DSD. The diagram describes a common conceptual route.

The author’s software-upsampling goal is to use the computer’s processing capacity to perform a selected conversion before the DAC sees the signal. This can replace or change part of the DAC’s digital interpolation and modulation workload. It cannot remove the DAC’s clock, conversion stage, analogue output, or analogue filtering. Whether the result improves a system depends on the software algorithm, the DAC implementation, and the listening chain.

## 7. Other terms

**Bit-perfect** means that sample values remain unchanged under specified conditions. It is a data-integrity property, not a complete description of CPU scheduling, buffering, device ownership, clocking, or analogue conversion.

A **digital player** or **network player** in audiophile discussions is often an x86, Arm, or Raspberry Pi computer running a playback-focused operating system and application. It may contain a DAC or output digital audio to an external DAC. Its intended improvements can involve background-service control, buffering, device access, format negotiation, electrical conditions, and clock implementation even when the sample values remain bit-perfect.

A **DAW**, or Digital Audio Workstation, records, edits, mixes, monitors, and exports audio. Its real-time monitoring path and offline export path can use different processing schedules and settings.

## Further reading

- [Atelier Studio README](README.md)
- [Atelier Studio Engineering Reference](Engineering%20Reference.md)
