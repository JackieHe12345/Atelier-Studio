<p align="center">
  <img src="assets/atelier-logo.png" alt="Atelier Studio" width="128">
</p>

<h1 align="center">Atelier Studio</h1>

<p align="center"><strong>Mastering · Upsampling · Hi-end Pure Playback</strong><br>A Focused Audio Workstation for Mastering, Upsampling, and Hi-end playback.</p>

<p align="center">Email: <a href="mailto:JackieHe12345@gmail.com">JackieHe12345@gmail.com</a> · Vx: JackieWorkingAcc · QQ: 1261965074</p>

<p align="center"><a href="README.md">English</a> · <a href="README (中文).md">中文</a></p>
<p align="center"><a href="Engineering Reference.md">(English) Engineering Reference (detailed code and technical information)</a></p>
<p align="center"><a href="Engineering Reference (中文).md">（中文）技术概况（代码细节与技术展示）</a></p>
<p align="center"><a href="Terms Used in Audio (Audiophile) Discussion.md">Audio/Audiophile terminology</a> · <a href="Terms Used in Audio (Audiophile) Discussions (中文).md">中文术语说明</a></p>

---

## What Atelier Studio is

Atelier Studio is a macOS audio processing and playback application. It brings together a dedicated mastering module, PCM and DSD conversion and upsampling (the application’s signature feature, covering PCM to PCM, PCM to DSD, DSD to PCM, and DSD to DSD), and its other signature feature, Hi-end pure playback. The author wanted to give listeners one application for the full range of these sound related tasks.

## Why Atelier Studio was made

Today, with AI, making an audio application that plays bit-perfect audio is almost as easy as drinking a glass of water. Read a file, send it to the device in the correct format, and verify the digital data, and a player that is technically correct can be built quickly. The author believes the real challenge for audio software is sound. The complete implementation around the algorithm, which the author calls the software “shell”, participates in the final listening result. The shell has to be done well for an application to be more than correct in theory.

Many software developers may focus on whether features are complete, formats are correct, and output is bit-perfect, without making the software shell a primary design goal. The author believes that the way audio enters the application, the processing it receives, CPU scheduling, data supplied from memory or disk, and negotiations with the DAC over clocking and the stream all contribute to the final sound. The author treats these parts as sound design and has repeatedly listened, compared, and adjusted them.

The author’s understanding of the software “shell” comes from long standing discussions in the Hi-Fi and DAW (Digital Audio Workstation, commonly called recording and mixing software) communities. Some listeners believe that certain digital audio player systems sound noticeably better than an ordinary Windows or macOS computer running even a “top tier” player. For example, reverse engineering the playback sections of “XXXXXX2000” and the “XXPlayer” upsampling application (with upsampling off, Dither set to “none”, and Bit Depth set to “default”, while following applicable laws) would likely show that both are bit-perfect. Yet their sound quality, resolution, and core performance can still seem worlds apart. The latter is among the best sounding computer players in the author’s experience.

In the relatively science minded fields of audio mixing and mastering, some engineers also believe that different DAWs can differ in overall character, core performance, and resolution during monitoring and final export, even when project settings are identical.

The author has experienced and tested these observations and believes they deserve serious engineering attention. Here, “shell” does not mean the visual interface. It means the complete implementation around the algorithm, including how it handles audio, schedules CPU and memory work, connects to devices, and forms the final sound.

### Mastering and Hi-End pure playback

The reason for making the mastering module is simple. When the author wants to remaster a song, using a traditional DAW means creating a project and importing the track, which is inconvenient. Atelier Studio makes the track ready to use by dragging it in. The author has also worked toward good sound in both monitoring and export, including the software shell described above.

As for pure playback, sometimes the author only wants to audition a few songs. Opening a separate digital player and transferring the music over the local network is a hassle for that. The author wanted a macOS application with sound good enough for serious listening, so this module was built. Its dedicated features are described below.

### Upsampling

After hearing good reports about “XXPlayer”, the author tried every Filter and Dither combination. To control the “compute machine” variable, the author used a separated core and bridge setup. The computer was tested as a non upsampling Roon Core, and as an upsampling Roon Core plus “XXPlayer” compute machine. The network player was used either as “XX NAA” for upsampling or as a Roon Bridge for direct playback.

Every combination produced problems the author could not accept. With upsampling, microdynamics, tone colour, and instrument body became less natural, sometimes with an artificial character. Vocal focus and instrument detail showed an obvious smearing. In A/B comparisons, returning to direct Roon playback restored the natural small movements of voices and instruments. Direct playback could sound better and even seem to contain more information.

The author does not describe upsampling as “creating information that was never there”. The more convincing idea is to use greater CPU power and a better algorithm to replace the DAC’s internal upsampling. Delta Sigma DACs normally include an internal upsampling stage. Upsampling therefore has a theoretical advantage, but every “XXPlayer” Filter and Dither combination sounding worse than no upsampling was unexpected. That is why the author decided to build an upsampling application and pursue an audible improvement instead of theory alone.

## Core audio design

### PCM Filters

Atelier Studio uses windowed sinc resampling. The Filter menu is intentionally focused on Studio 4096, Studio 8192, Linear phase, Minimum phase, and Intermediate phase. Each choice has a clear purpose, so the listener does not need to guess among many similar names.

| Filter | Length | Phase response |
| --- | ---: | --- |
| Minimum phase / Studio 4096 | 4096 | Minimum phase |
| Linear / Studio 4096 | 4096 | Linear phase |
| Minimum phase / Studio 8192 | 8192 | Minimum phase |
| Linear / Studio 8192 | 8192 | Linear phase |
| Intermediate phase / Studio 8192 / 0.25 | 8192 | Intermediate, 0.25 |
| Intermediate phase / Studio 8192 / 0.50 | 8192 | Intermediate, 0.50 |
| Intermediate phase / Studio 8192 / 0.75 | 8192 | Intermediate, 0.75 |

**Linear phase** uses a symmetric impulse response, with transient energy distributed before and after the main impulse. **Minimum phase** concentrates the response after the main impulse and avoids the pre ringing associated with a linear phase response. **Intermediate phase** interpolates the unwrapped phase between the two responses while keeping the amplitude response as consistent as possible.

The values `0.25`, `0.50`, and `0.75` are interpolation ratios. They are not sample rate, bandwidth, or volume controls. `0.25` stays closer to linear phase and is useful when the listener wants most of the linear phase character with less pre ringing tendency. `0.50` is a balanced starting point. `0.75` stays closer to minimum phase and suits listeners who prefer that transient shape while retaining an intermediate transition.

4096 and 8192 are filter lengths. 8192 uses a longer impulse response for finer frequency selectivity and requires more coefficient preparation and computation. For resampling, Atelier Studio represents the input to output rate ratio as an integer ratio, places each output sample accurately on the input time axis, and uses a matching polyphase branch for its fractional position. Each branch is DC normalised so a constant input level remains constant after conversion. If the input and output rates are identical, the resampling kernel is bypassed.

### PCM Dithers

Dither addresses quantisation error at the PCM output bit depth. It is separate from sample rate conversion.

| Dither | Purpose |
| --- | --- |
| None | No additional dither or noise shaping. |
| TPDF | Adds triangular probability density dither to decorrelate quantisation error. |
| NS16 / Adaptive (TPDF) | TPDF plus 16th order error feedback noise shaping, moving more noise toward higher frequencies. The coefficient set follows the output sample rate. |
| NS1 / No dither | First order error feedback noise shaping without additional TPDF dither. |

“Adaptive” here does not analyse the music or change the sound in real time. It selects the matching NS16 noise shaping coefficients for the output sample rate. DSD 1 bit modulation has its own quantisation and noise shaping path, so PCM Dither settings do not apply to DSD modulation.

### Author designed DSD Modulators

Atelier Studio provides DSD5, DSD7, and a DSD256 specific **DSD9 / Ultra 256** modulator. “XXPlayer” reaches 7th order, so the author designed a 9th order solution. Listening tests of DSD9 have been highly satisfying.

A DSD modulator converts high rate PCM into a 1 bit DSD stream and shapes quantisation noise outside the audio band. Higher order gives more design freedom, but requires stricter control of feedback state, stability, and input headroom. DSD9 uses a ninth order noise transfer function for DSD256. The design considers error power from 20 Hz to 20 kHz and in the 20 to 100 kHz ultrasonic region. NTF peak is constrained below 1.33 and pole radius below 0.985. Seven Legendre distributed zeros cover the audio band and one ultrasonic conjugate pair completes the nine zeros. The poles are jointly optimised for in band error, ultrasonic noise shape, and stability.

Coefficients are fixed during design and used directly during playback. PCM is first resampled to the conversion rate, then the modulator creates independent left and right 1 bit streams. The ninth order feedback structure is formed from cascaded second order sections. Non finite or out of range state is treated as overload and reported rather than silently reset or hidden by a limiter. DSD9 is for DSD256. DSD64 and DSD128 use their matched DSD5 or DSD7 configurations.

### Level and conversion path

PCM to PCM follows explicit rules based on the measured source True Peak. A source above −0.55 dBTP is brought to −0.55 dBTP before upsampling. A source between −1.2 and −0.55 dBTP keeps its level. A source at or below −1.2 dBTP keeps its input level and receives +0.6 dB after upsampling. PCM to DSD is normalised to −1.1 dBTP before conversion. DSD to PCM does not perform source True Peak detection or normalisation. This avoids a limiter changing the tone or transient simply because inter sample peaks exceed 0 dBFS.

### Pure playback and Core Audio output

The author’s listening indicates that Atelier Studio pure playback exceeds “XXPlayer” with upsampling off and Bit Depth set to Default. The playback path is designed to be simple and clean. Atelier Studio provides three separate options, and the author recommends enabling all three.

| Option | Controls | What it does | Difference |
| --- | --- | --- | --- |
| Core Audio Hog Mode | Device ownership | Requests ownership of the complete Core Audio device so other applications and system alerts cannot open it. | Controls which process owns the device. It does not choose sample rate or disable mixing. |
| Exclusive mode | Playback ownership and output format | Atelier holds the device and manages sample rate and bit depth for the current track. | It is device and format management. It does not by itself make the stream non mixable. |
| Non mixable stream | Stream format and mixing path | Requests a matching non mixable stream so Core Audio does not mix other applications or insert system sample rate conversion. | It controls how the stream passes through Core Audio. The device must support the requested format and the application must own the device. |

These are three layers of control. Non mixable mode may automatically obtain Hog ownership because macOS requires device ownership. When switching modes, Atelier stops the device callback, applies the virtual and physical formats, waits for Core Audio to confirm them, reopens the device, and checks the actual device and stream format. If the device does not support the format, another process owns it, or a format change fails, Atelier reports the actual failure stage and attempts to restore the previous device state.

Pure playback also includes playback buffering, full song RAM caching, CPU scheduling that keeps background analysis away from the real time path, parallel offline processing with ordered feedback and quantisation, and the option to close unnecessary meters. RAM caching reduces disk and file system activity during playback and gives the audio supply a more stable timing environment. In the author’s design, this stability contributes to better sound quality.

## Features

- PCM sample rate conversion and file export
- PCM to DSD64, DSD128, and DSD256
- DSD5, DSD7, and the DSD256 specific DSD9 modulator
- Linear, minimum, and intermediate phase PCM Filters
- PCM Dithers and noise shaping
- Mastering workflow, plug in inserts, templates, and full chain bypass
- Real time monitoring and pure playback playlist
- Core Audio device selection, Hog Mode, Exclusive, and Non mixable output
- VU, Peak, True Peak, LUFS, and stereo phase metering
- Progress, cancellation, and conversion error reporting

## Interface preview

### Mastering
![Atelier Studio mastering](assets/screenshots/en/mastering.png)

### PCM upsampling and format conversion
![Atelier Studio upsampling](assets/screenshots/en/upsampling.png)

### Pure playback
![Atelier Studio pure playback](assets/screenshots/en/pure-playback.png)

## Upsampling roadmap

Existing **DSD to DSD** and **PCM to DSD** algorithms will continue to be improved. This is the author’s own algorithm path and remains separate from future work based on the original “XXPlayer” algorithms. Planned controls include 1x and Nx Oversampling Filters for PCM to DSD, DSD Integrator and Conversion for DSD to DSD, and Noise Filter and Conversion for DSD to PCM, in addition to the settings that already exist. These features will be added after design, parameter verification, and listening confirmation.

## Future features

### Virtual computer output device
Atelier Studio will provide an output device visible in the computer’s system settings. QQ Music, Apple Music, browser video, and other applications will be able to send audio to Atelier Studio for upsampling without a DLNA detour.

### Windows version
The author also plans a Windows version. Windows offers more areas to investigate in CPU scheduling, memory scheduling, audio architecture, device access, system mixing, driver interfaces, and format control. Bringing Atelier Studio’s sound goals to Windows will require deeper research into those paths.

### Real time network output
Atelier Studio will eventually send its real time upsampled output directly to “XX NAA” or Roon Bridge. The author will handle the relevant discovery, transport, and playback control protocols to avoid extra software layers.

## Download

**Version and product plan**

**Atelier Studio** is a paid application priced at **350 RMB (CNY/Chinese Yuan)**. Payment in an equivalent amount of **55 USDT worth of cryptocurrency** is also accepted, including **USDT, USDC, BTC, ETH, and SOL**. After purchase, all subsequent versions receive permanent updates.

A version with the upsampling module removed will be released soon for free trial. Upsampling is the main feature of Atelier Studio, and listening files (comparisons between the original songs and upsampled ones) will be provided in this GitHub repository. You may also send a song to the author by Email, Vx, or QQ for an upsampling audition. If you do not like the upsampling result, please do not consider buying the Studio edition.

Future versions will include ready to use mastering plug in preset combinations chosen by the author, including Sony digital tape mastering machines and Studer A800 tape machines. The parameters will be prepared and verified as plug and play. No manual plug in installation or preset parameter setup will be required, while normal DAW style external plug in use will remain possible.

## Disclaimer

Atelier Studio is independently developed. “XXPlayer”, Roon, “XXiver”, and “XXXXXX2000” are mentioned only to explain the author’s design motivation and listening comparisons. They do not imply affiliation or endorsement. Results from upsampling, Filters, Dither, or DSD Modulators can vary with material, equipment, and listener.
