# 📡 Data Communication: Preliminary MCQ Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis:** Bangladesh Bank circular 95/2026 lists *Data Communication* in the ICT syllabus (Preliminary ICT = 70 marks of 100). Detailed sub-topics: Analog/Digital signals · Transmission modes · Serial vs Parallel, Sync vs Async · Bandwidth, Throughput, Latency · Attenuation, Noise, Modulation · FDM/TDM/WDM · Transmission media · Error detection, CRC, Checksum, Hamming code
> (Reference texts: Behrouz A. Forouzan *Data Communications and Networking*; William Stallings *Data and Computer Communications*)
>
> **How to use:** Part A is the core bank carried over from the topic notes; Part B is a newer practice set. Attempt each question before reading its green **Answer** box. Marking: +1 per correct answer, −0.25 per wrong answer.
>
> ⭐ = very frequently asked (⭐⭐/⭐⭐⭐ for higher priority)  |  🧮 = numerical / trace problem  |  📜 = asked in a previous exam (source in brackets after the question)
>
> 🔗 Physical-layer and data-link MCQs (media, encoding, multiplexing, framing, error and flow control) are also in `09 - Computer Networking/Networking_MCQ.md` sections A2–A3.

---

## 📑 Table of Contents

- [Part A: Core MCQs](#part-a-core-mcqs)
  - [A1. Signals: Analog, Digital, Periodic, Composite](#a1-signals-analog-digital-periodic-composite)
  - [A2. Transmission Modes, Serial/Parallel, Sync/Async](#a2-transmission-modes-serialparallel-syncasync)
  - [A3. Bandwidth, Throughput, Latency, Impairments](#a3-bandwidth-throughput-latency-impairments)
  - [A4. Encoding and Modulation](#a4-encoding-and-modulation)
  - [A5. Multiplexing and Transmission Media](#a5-multiplexing-and-transmission-media)
  - [A6. Error Detection and Correction](#a6-error-detection-and-correction)
- [Part B: Practice Set](#part-b-practice-set)
  - [B1. Signals and Spectrum](#b1-signals-and-spectrum)
  - [B2. Data Rate Limits and Performance](#b2-data-rate-limits-and-performance)
  - [B3. Line Coding and Block Coding](#b3-line-coding-and-block-coding)
  - [B4. Modulation and PCM](#b4-modulation-and-pcm)
  - [B5. Multiplexing, Spread Spectrum and Multiple Access](#b5-multiplexing-spread-spectrum-and-multiple-access)
  - [B6. Transmission Media and Wireless](#b6-transmission-media-and-wireless)
  - [B7. Error Detection and Correction](#b7-error-detection-and-correction)
  - [B8. Previous-Exam Questions](#b8-previous-exam-questions)

---

# Part A: Core MCQs

## A1. Signals: Analog, Digital, Periodic, Composite

**1.** ⭐ An analog signal:
- (a) Has a limited number of discrete values
- (b) Has infinitely many values in a continuous range
- (c) Is always periodic
- (d) Can only be 0 or 1

<details><summary>Answer</summary>

**(b) Continuous.** A digital signal has a limited number of defined levels (e.g. 2 for binary).
</details>

**2.** 🧮 A periodic signal completes one cycle in 1 ms. Its frequency is:
- (a) 1 Hz
- (b) 100 Hz
- (c) 1 kHz
- (d) 1 MHz

<details><summary>Answer</summary>

**(c) 1 kHz:** f = 1 / T = 1 / 0.001 s.
</details>

**3.** The three characteristics that fully describe a sine wave are:
- (a) Amplitude, frequency, phase
- (b) Bit rate, baud rate, bandwidth
- (c) Voltage, current, resistance
- (d) Noise, distortion, attenuation

<details><summary>Answer</summary>

**(a).** Wavelength λ = propagation speed / frequency.
</details>

**4.** ⭐ 🧮 A composite signal contains frequencies from 1000 Hz to 5000 Hz. Its bandwidth is:
- (a) 5000 Hz
- (b) 4000 Hz
- (c) 6000 Hz
- (d) 1000 Hz

<details><summary>Answer</summary>

**(b) 4000 Hz** = f_high − f_low.
</details>

**5.** According to Fourier analysis, a digital (square) signal is:
- (a) A single sine wave
- (b) A composite of a fundamental frequency and infinitely many odd harmonics
- (c) Purely DC
- (d) Not representable by sine waves

<details><summary>Answer</summary>

**(b).** So a perfect digital signal needs infinite bandwidth; real channels pass only some harmonics (low-pass channel).
</details>

**6.** 🧮 A digital signal has 8 levels. How many bits per level?
- (a) 2
- (b) 3
- (c) 8
- (d) 4

<details><summary>Answer</summary>

**(b) 3** = log₂ 8.
</details>

**7.** ⭐ Bit rate vs baud rate:
- (a) Always equal
- (b) Bit rate = bits per second; baud rate = signal elements per second; bit rate = baud × bits per signal element
- (c) Baud rate is always higher
- (d) Baud is measured in bytes

<details><summary>Answer</summary>

**(b).** e.g. 16-QAM at 1000 baud → 4000 bps.
</details>

## A2. Transmission Modes, Serial/Parallel, Sync/Async

**8.** ⭐ A keyboard-to-computer link, where data flows only one way, is:
- (a) Simplex
- (b) Half-duplex
- (c) Full-duplex
- (d) Multiplex

<details><summary>Answer</summary>

**(a) Simplex.** Also: TV broadcast, radio, monitor.
</details>

**9.** ⭐ A walkie-talkie is an example of:
- (a) Simplex
- (b) Half-duplex
- (c) Full-duplex
- (d) Broadcast only

<details><summary>Answer</summary>

**(b) Half-duplex:** both directions, but one at a time. Full-duplex = both simultaneously (telephone, modern Ethernet).
</details>

**10.** ⭐ Parallel transmission compared with serial:
- (a) Is cheaper over long distances
- (b) Sends multiple bits simultaneously over multiple wires; faster over short distances but suffers skew and crosstalk over long distances
- (c) Uses one wire
- (d) Is used for all long-distance links

<details><summary>Answer</summary>

**(b).** Serial = one bit at a time on one line; cheaper, used for long distances and now for high speed too (USB, SATA, PCIe).
</details>

**11.** ⭐ In asynchronous serial transmission, each byte is framed by:
- (a) A preamble and postamble only
- (b) A start bit (0) and one or more stop bits (1)
- (c) A clock signal
- (d) Nothing

<details><summary>Answer</summary>

**(b).** Gaps between bytes can vary. Asynchronous at the byte level, synchronized within the byte.
</details>

**12.** 🧮 Asynchronous transmission with 8 data bits, 1 start bit and 1 stop bit has an efficiency of:
- (a) 100%
- (b) 80%
- (c) 90%
- (d) 72.7%

<details><summary>Answer</summary>

**(b) 80%** = 8/10. With a parity bit and 2 stop bits: 8/12 = 66.7%.
</details>

**13.** Synchronous transmission:
- (a) Uses start and stop bits for every byte
- (b) Sends bits as a continuous stream in frames without gaps; sender and receiver share timing (clock or embedded clock)
- (c) Is slower than asynchronous
- (d) Is only used for keyboards

<details><summary>Answer</summary>

**(b).** More efficient (less overhead), used for high-speed data. **Isochronous** = guaranteed constant rate (real-time audio/video).
</details>

**14.** The serial protocol used by UART/RS-232 is typically:
- (a) Synchronous
- (b) Asynchronous
- (c) Isochronous
- (d) Parallel

<details><summary>Answer</summary>

**(b) Asynchronous.** USART chips (8251) support both modes.
</details>

## A3. Bandwidth, Throughput, Latency, Impairments

**15.** ⭐ The actual rate at which data is successfully transferred is:
- (a) Bandwidth
- (b) Throughput
- (c) Latency
- (d) Jitter

<details><summary>Answer</summary>

**(b) Throughput** (≤ bandwidth). Bandwidth = capacity (Hz for analog, bps for digital).
</details>

**16.** ⭐ Latency is the sum of:
- (a) Propagation + transmission + queuing + processing delays
- (b) Bandwidth + throughput
- (c) Jitter + noise
- (d) Only propagation delay

<details><summary>Answer</summary>

**(a).** Propagation = distance / speed; transmission = message size / bandwidth.
</details>

**17.** 🧮 A 1 MB file (8 × 10⁶ bits) is sent over a 10 Mbps link. The transmission delay is:
- (a) 0.08 s
- (b) 0.8 s
- (c) 8 s
- (d) 0.1 s

<details><summary>Answer</summary>

**(b) 0.8 s** = 8 × 10⁶ / 10⁷.
</details>

**18.** 🧮 Distance 12,000 km, propagation speed 2.4 × 10⁸ m/s. The propagation delay is:
- (a) 5 ms
- (b) 50 ms
- (c) 500 ms
- (d) 0.5 ms

<details><summary>Answer</summary>

**(b) 50 ms** = 1.2 × 10⁷ / 2.4 × 10⁸.
</details>

**19.** Variation in packet delay is called:
- (a) Latency
- (b) Jitter
- (c) Attenuation
- (d) Crosstalk

<details><summary>Answer</summary>

**(b) Jitter**, harmful for voice/video (fixed with jitter buffers).
</details>

**20.** ⭐ The three causes of transmission impairment are:
- (a) Attenuation, distortion, noise
- (b) Bandwidth, latency, throughput
- (c) Simplex, duplex, half-duplex
- (d) FDM, TDM, WDM

<details><summary>Answer</summary>

**(a).** Attenuation = loss of energy (fixed by amplifiers/repeaters). Distortion = shape change (different frequency components travel at different speeds). Noise = unwanted signal (thermal, induced, crosstalk, impulse).
</details>

**21.** 🧮 A signal with 100 mW power is attenuated to 1 mW. The loss in dB is:
- (a) −10 dB
- (b) −20 dB
- (c) −100 dB
- (d) −2 dB

<details><summary>Answer</summary>

**(b) −20 dB:** 10 log₁₀(1/100) = 10 × (−2) = −20 dB. Halving power = −3 dB.
</details>

**22.** Noise caused by signals in one wire interfering with an adjacent wire is:
- (a) Thermal noise
- (b) Crosstalk
- (c) Impulse noise
- (d) Shot noise

<details><summary>Answer</summary>

**(b) Crosstalk** (reduced by twisting pairs). Thermal noise = random electron motion (unavoidable). Impulse noise = spikes (lightning, power lines).
</details>

## A4. Encoding and Modulation

**23.** ⭐ Converting digital data to a digital signal is called:
- (a) Line coding
- (b) Modulation
- (c) Sampling
- (d) Multiplexing

<details><summary>Answer</summary>

**(a) Line coding** (NRZ, Manchester, AMI, …). Four conversions: digital → digital (line coding), analog → digital (PCM, delta modulation), digital → analog (ASK, FSK, PSK, QAM), analog → analog (AM, FM, PM).
</details>

**24.** The line code in which a "1" is represented by alternating positive and negative voltages and "0" by zero voltage is:
- (a) NRZ-L
- (b) AMI (bipolar)
- (c) Manchester
- (d) RZ

<details><summary>Answer</summary>

**(b) AMI** (Alternate Mark Inversion). Pseudoternary is the reverse. B8ZS and HDB3 scramble long runs of zeros for synchronization.
</details>

**25.** Differential Manchester encoding is used in:
- (a) Fast Ethernet
- (b) Token Ring (IEEE 802.5)
- (c) Wi-Fi
- (d) DSL

<details><summary>Answer</summary>

**(b) Token Ring.** Manchester → 10 Mbps Ethernet. 4B/5B + MLT-3 → 100BASE-TX. 8B/10B → Gigabit Ethernet (fiber).
</details>

**26.** ⭐ 🧮 According to the Nyquist sampling theorem, a voice signal with maximum frequency 4 kHz must be sampled at least at:
- (a) 4,000 samples/s
- (b) 8,000 samples/s
- (c) 2,000 samples/s
- (d) 16,000 samples/s

<details><summary>Answer</summary>

**(b) 8,000 samples/s** (2 × f_max). With 8 bits/sample → **64 kbps** (standard digital voice channel, DS0).
</details>

**27.** The three steps of PCM are:
- (a) Sampling, quantization, encoding
- (b) Modulation, demodulation, filtering
- (c) Framing, flow control, error control
- (d) Amplification, filtering, sampling

<details><summary>Answer</summary>

**(a).** Quantization introduces **quantization error/noise**; SNR_dB ≈ 6.02 n + 1.76 for n bits per sample.
</details>

**28.** ⭐ Which digital-to-analog technique varies the frequency of the carrier?
- (a) ASK
- (b) FSK
- (c) PSK
- (d) QAM

<details><summary>Answer</summary>

**(b) FSK.** ASK = amplitude (most noise-susceptible). PSK = phase (BPSK, QPSK). QAM = amplitude + phase (most efficient).
</details>

**29.** 🧮 QPSK transmits how many bits per signal element?
- (a) 1
- (b) 2
- (c) 4
- (d) 8

<details><summary>Answer</summary>

**(b) 2** (4 phases). 16-QAM = 4 bits; 64-QAM = 6 bits; 256-QAM = 8 bits.
</details>

**30.** FM radio is an example of:
- (a) Digital-to-analog conversion
- (b) Analog-to-analog modulation
- (c) Line coding
- (d) PCM

<details><summary>Answer</summary>

**(b) Analog-to-analog.** AM bandwidth = 2B; FM bandwidth ≈ 2(1 + β)B (Carson's rule).
</details>

## A5. Multiplexing and Transmission Media

**31.** ⭐ Multiplexing is:
- (a) Dividing one signal into many
- (b) Combining multiple signals to share a single link
- (c) Encrypting signals
- (d) Amplifying signals

<details><summary>Answer</summary>

**(b).** MUX at the sender, DEMUX at the receiver.
</details>

**32.** ⭐ Radio and TV broadcasting use:
- (a) TDM
- (b) FDM
- (c) WDM
- (d) CDM

<details><summary>Answer</summary>

**(b) FDM** (each station on its own frequency band, separated by **guard bands**). WDM = FDM for light (optical fiber). TDM = time slots (digital).
</details>

**33.** 🧮 Four 1 kbps sources are combined with synchronous TDM, one bit per slot. The output frame rate and link rate are:
- (a) 1000 frames/s, 4 kbps
- (b) 4000 frames/s, 4 kbps
- (c) 1000 frames/s, 1 kbps
- (d) 250 frames/s, 4 kbps

<details><summary>Answer</summary>

**(a).** Frame rate = input rate per source / bits per slot = 1000 frames/s; link rate = 4 × 1 kbps = 4 kbps (plus any framing bits). Each bit's duration on the link = 1/4 of the input bit duration.
</details>

**34.** Statistical TDM differs from synchronous TDM in that:
- (a) Slots are allocated dynamically only to sources with data; slots carry addresses
- (b) Every source gets a fixed slot whether it has data or not
- (c) It uses frequency bands
- (d) It cannot be used for data

<details><summary>Answer</summary>

**(a).** More efficient for bursty traffic.
</details>

**35.** 🧮 A T1 line multiplexes 24 voice channels at 64 kbps each plus 8 kbps framing. Its rate is:
- (a) 1.536 Mbps
- (b) 1.544 Mbps
- (c) 2.048 Mbps
- (d) 64 kbps

<details><summary>Answer</summary>

**(b) 1.544 Mbps** = 24 × 64 + 8 kbps. European **E1** = 32 × 64 kbps = 2.048 Mbps (30 voice + 2 control).
</details>

**36.** In CDMA, users share the channel by:
- (a) Different time slots
- (b) Different frequency bands
- (c) Unique orthogonal codes (chip sequences)
- (d) Different wavelengths

<details><summary>Answer</summary>

**(c).** Spread-spectrum techniques: FHSS (frequency hopping, Bluetooth) and DSSS (direct sequence, original Wi-Fi 802.11b).
</details>

**37.** ⭐ Which is a guided (wired) medium?
- (a) Radio waves
- (b) Microwaves
- (c) Coaxial cable
- (d) Infrared

<details><summary>Answer</summary>

**(c) Coaxial cable.** Guided: twisted pair, coaxial, optical fiber. Unguided (wireless): radio, microwave, infrared, satellite.
</details>

**38.** Light stays inside an optical fiber because of:
- (a) Refraction only
- (b) Total internal reflection (core has higher refractive index than cladding)
- (c) Diffraction
- (d) Magnetic fields

<details><summary>Answer</summary>

**(b).** Multimode (thicker core, LED, shorter distance, modal dispersion) vs single-mode (thin core ~9 µm, laser, longest distance, highest bandwidth).
</details>

**39.** Microwave transmission requires:
- (a) No line of sight
- (b) Line-of-sight between antennas (towers)
- (c) Copper wire
- (d) Underground cables

<details><summary>Answer</summary>

**(b) Line of sight** (1–300 GHz, unidirectional dish antennas). Radio waves (3 kHz–1 GHz) are omnidirectional and penetrate walls. Infrared is short range and cannot pass walls.
</details>

**40.** 🧮 A geostationary satellite is about 36,000 km above Earth. The one-way (up + down) propagation delay is about:
- (a) 12 ms
- (b) 120 ms
- (c) 240 ms
- (d) 2.4 s

<details><summary>Answer</summary>

**(c) ≈ 240 ms** = 2 × 3.6 × 10⁷ m / 3 × 10⁸ m/s. Round trip ≈ 480 ms. LEO constellations (e.g. Starlink, ~550 km) have far lower latency.
</details>

## A6. Error Detection and Correction

**41.** ⭐ A burst error of length 5 means:
- (a) Exactly 5 bits are in error
- (b) The first and last corrupted bits are 5 bits apart (inclusive); bits in between may or may not be corrupted
- (c) 5 frames are lost
- (d) The error lasts 5 seconds

<details><summary>Answer</summary>

**(b).** Single-bit errors are rare in serial transmission; burst errors are more common.
</details>

**42.** 🧮 Using even parity, the parity bit for 1101001 is:
- (a) 0
- (b) 1
- (c) 2
- (d) Not defined

<details><summary>Answer</summary>

**(a) 0:** the data has four 1s (even), so parity = 0. With odd parity it would be 1.
</details>

**43.** Two-dimensional parity check can:
- (a) Detect all errors
- (b) Detect all 1-, 2- and 3-bit errors and correct single-bit errors, but miss some 4-bit errors
- (c) Only detect odd numbers of errors
- (d) Correct all burst errors

<details><summary>Answer</summary>

**(b).** A 4-bit error at the corners of a rectangle goes undetected.
</details>

**44.** ⭐ 🧮 A code has minimum Hamming distance 5. It can correct up to:
- (a) 1 error
- (b) 2 errors
- (c) 4 errors
- (d) 5 errors

<details><summary>Answer</summary>

**(b) 2:** d_min = 2t + 1 → t = 2. It can detect up to d_min − 1 = 4 errors.
</details>

**45.** 🧮 CRC with generator polynomial x³ + x + 1 corresponds to the divisor:
- (a) 1011
- (b) 1101
- (c) 111
- (d) 1001

<details><summary>Answer</summary>

**(a) 1011** (x³ = 1, x² = 0, x¹ = 1, x⁰ = 1). The degree (3) is the number of CRC bits appended.
</details>

**46.** A CRC with a generator of degree r detects all burst errors of length:
- (a) ≤ r
- (b) > 2r
- (c) Exactly 1
- (d) None

<details><summary>Answer</summary>

**(a) ≤ r** (if the generator has more than one term and the x⁰ coefficient is 1). Ethernet uses **CRC-32**.
</details>

**47.** Forward error correction (FEC) vs retransmission (ARQ):
- (a) FEC corrects errors at the receiver using redundant bits without retransmission
- (b) FEC always retransmits
- (c) ARQ needs no feedback channel
- (d) Same thing

<details><summary>Answer</summary>

**(a).** FEC is used when retransmission is costly or impossible (satellite, deep space, broadcast, real-time streaming). Codes: Hamming, Reed-Solomon (CDs, QR codes), convolutional, LDPC, Turbo.
</details>

---

# Part B: Practice Set

## B1. Signals and Spectrum

**48.** 🧮 A signal has a frequency of 5 kHz. Its period is:
- (a) 5 ms
- (b) 200 μs
- (c) 2 ms
- (d) 20 μs

<details><summary>Answer</summary>

**(b) 200 μs:** T = 1/f = 1/5000 s = 0.0002 s = 200 μs.
</details>

**49.** 🧮 A sine wave is shifted by **1/6 of a cycle** relative to time 0. Its phase is:
- (a) 30°
- (b) 60°
- (c) 90°
- (d) 120°

<details><summary>Answer</summary>

**(b) 60°:** 1/6 × 360° = 60° (= π/3 rad).
</details>

**50.** 🧮 The wavelength of a 100 MHz signal in air (c = 3 × 10⁸ m/s) is:
- (a) 30 m
- (b) 3 m
- (c) 0.3 m
- (d) 300 m

<details><summary>Answer</summary>

**(b) 3 m:** λ = c/f = 3 × 10⁸ / 10⁸ = 3 m. This is why FM radio antennas are about a metre long.
</details>

**51.** 🧮 A periodic composite signal has a bandwidth of 20 Hz and its highest frequency is 60 Hz. Its lowest frequency is:
- (a) 20 Hz
- (b) 40 Hz
- (c) 80 Hz
- (d) 30 Hz

<details><summary>Answer</summary>

**(b) 40 Hz:** Bandwidth = f_high − f_low, so f_low = 60 − 20 = 40 Hz.
</details>

**52.** In the frequency domain, a single pure sine wave appears as:
- (a) A flat line across all frequencies
- (b) One spike at its frequency
- (c) Two spikes
- (d) A square wave

<details><summary>Answer</summary>

**(b) One spike at its frequency:** A composite signal shows several spikes (periodic) or a continuous band (non-periodic).
</details>

**53.** A signal with frequency **zero** is:
- (a) Infinitely fast
- (b) A constant (DC) value that never changes
- (c) Undefined
- (d) A square wave

<details><summary>Answer</summary>

**(b) A constant (DC) value that never changes:** Frequency measures the rate of change. No change means f = 0, and an infinite change rate means f → ∞.
</details>

**54.** 🧮 To send **4 bits per signal element**, the number of signal levels needed is:
- (a) 4
- (b) 8
- (c) 16
- (d) 32

<details><summary>Answer</summary>

**(c) 16:** L = 2ⁿ = 2⁴ = 16.
</details>

**55.** 🧮 The bit interval (bit duration) at 2 kbps is:
- (a) 2 ms
- (b) 0.5 ms
- (c) 0.2 ms
- (d) 5 ms

<details><summary>Answer</summary>

**(b) 0.5 ms:** Bit duration = 1 / bit rate = 1/2000 s = 0.5 ms.
</details>

**56.** **Baseband** transmission of a digital signal requires a:
- (a) Band-pass channel
- (b) Low-pass channel with wide bandwidth starting at 0 Hz
- (c) Satellite channel only
- (d) Modem always

<details><summary>Answer</summary>

**(b) Low-pass channel with wide bandwidth starting at 0 Hz:** Over a band-pass channel (e.g. a telephone line or radio), the signal must first be modulated onto a carrier (broadband transmission).
</details>

**57.** A digital square wave, when analysed by Fourier, contains:
- (a) Only its fundamental frequency
- (b) Its fundamental plus odd harmonics (in theory infinitely many)
- (c) Only even harmonics
- (d) No frequency components

<details><summary>Answer</summary>

**(b) Its fundamental plus odd harmonics (in theory infinitely many):** A practical channel passes only the first few harmonics, so the received edges become rounded.
</details>

## B2. Data Rate Limits and Performance

**58.** ⭐ 🧮 A noiseless channel with 20 kHz bandwidth uses 4 signal levels. The maximum bit rate (Nyquist) is:
- (a) 40 kbps
- (b) 80 kbps
- (c) 160 kbps
- (d) 20 kbps

<details><summary>Answer</summary>

**(b) 80 kbps:** Nyquist: BitRate = 2B log₂ L = 2 × 20,000 × 2 = 80 kbps.
</details>

**59.** 🧮 We need 265 kbps over a noiseless 20 kHz channel. How many signal levels are needed?
- (a) 64
- (b) About 98.7, so in practice 128 levels
- (c) 16
- (d) 265

<details><summary>Answer</summary>

**(b) About 98.7, so in practice 128 levels:** 265,000 = 2 × 20,000 × log₂ L gives log₂ L = 6.625 and L ≈ 98.7. Levels must be a power of 2, so use 128 levels (or lower the rate to use 64).
</details>

**60.** ⭐ 🧮 A telephone line has 3000 Hz bandwidth and SNR = 3162 (about 35 dB). Its Shannon capacity is about:
- (a) 3 kbps
- (b) 9.6 kbps
- (c) 34.9 kbps
- (d) 56 kbps

<details><summary>Answer</summary>

**(c) 34.9 kbps:** C = B log₂(1 + SNR) = 3000 × log₂ 3163 ≈ 3000 × 11.63 ≈ 34,880 bps.
</details>

**61.** 🧮 A channel has B = 1 MHz and SNR = 63. Its Shannon capacity is:
- (a) 1 Mbps
- (b) 6 Mbps
- (c) 63 Mbps
- (d) 2 Mbps

<details><summary>Answer</summary>

**(b) 6 Mbps:** C = 10⁶ × log₂ 64 = 6 Mbps. This is the upper limit; a practical design might use 4 Mbps with Nyquist 4 levels.
</details>

**62.** 🧮 An SNR of 30 dB corresponds to a power ratio of:
- (a) 30
- (b) 300
- (c) 1000
- (d) 3

<details><summary>Answer</summary>

**(c) 1000:** SNR_dB = 10 log₁₀ SNR, so SNR = 10³ = 1000.
</details>

**63.** Shannon's capacity formula shows that the maximum data rate of a **noisy** channel depends on:
- (a) The number of signal levels only
- (b) Bandwidth and signal-to-noise ratio
- (c) Cable colour
- (d) The modulation name only

<details><summary>Answer</summary>

**(b) Bandwidth and signal-to-noise ratio:** No number of levels can beat the Shannon limit. Nyquist (noiseless channel) depends on bandwidth and levels.
</details>

**64.** ⭐ 🧮 A 10 Mbps network carries 12,000 frames per minute, each of 10,000 bits. Its throughput is:
- (a) 10 Mbps
- (b) 2 Mbps
- (c) 12 Mbps
- (d) 1.2 Mbps

<details><summary>Answer</summary>

**(b) 2 Mbps:** Throughput = (12,000 × 10,000) / 60 = 2 × 10⁶ bps. Bandwidth (capacity) is 10 Mbps; throughput is what is actually achieved.
</details>

**65.** 🧮 A link has 1 Mbps bandwidth and 2 ms one-way delay. The **bandwidth-delay product** is:
- (a) 2 bits
- (b) 2000 bits
- (c) 500 bits
- (d) 2 Mb

<details><summary>Answer</summary>

**(b) 2000 bits:** 10⁶ × 0.002 = 2000 bits: the maximum number of bits "in flight" on the link.
</details>

**66.** 🧮 The transmission time of a 2.5 KB message (2500 bytes) on a 1 Gbps link is:
- (a) 2.5 μs
- (b) 20 μs
- (c) 2 ms
- (d) 20 ms

<details><summary>Answer</summary>

**(b) 20 μs:** 2500 × 8 = 20,000 bits; 20,000 / 10⁹ = 20 μs. Over 12,000 km the propagation delay (50 ms) would dominate.
</details>

**67.** 🧮 A bit is sent at 1 Mbps over a medium where the signal travels at 2 × 10⁸ m/s. The **bit length** is:
- (a) 2 m
- (b) 200 m
- (c) 2 km
- (d) 20 cm

<details><summary>Answer</summary>

**(b) 200 m:** Bit length = propagation speed × bit duration = 2 × 10⁸ × 10⁻⁶ = 200 m.
</details>

**68.** 🧮 A signal's power is **halved**. The attenuation in dB is:
- (a) −1 dB
- (b) −2 dB
- (c) −3 dB
- (d) −6 dB

<details><summary>Answer</summary>

**(c) −3 dB:** 10 log₁₀(0.5) ≈ −3 dB. Halving the voltage would be −6 dB.
</details>

**69.** 🧮 A signal passes through stages of −3 dB, +7 dB and −3 dB. The overall gain is:
- (a) +1 dB
- (b) −1 dB
- (c) +13 dB
- (d) 0 dB

<details><summary>Answer</summary>

**(a) +1 dB:** Decibels add along a chain: −3 + 7 − 3 = +1 dB. This is why dB is convenient.
</details>

**70.** ⭐ 🧮 PCM digitises a voice band of 4 kHz at 8 bits per sample. The resulting bit rate is:
- (a) 32 kbps
- (b) 64 kbps
- (c) 128 kbps
- (d) 8 kbps

<details><summary>Answer</summary>

**(b) 64 kbps:** Nyquist sampling = 2 × 4000 = 8000 samples/s; × 8 bits = 64 kbps, the standard DS0 voice channel.
</details>

**71.** **Distortion** of a composite signal is caused by:
- (a) Thermal motion of electrons
- (b) Different frequency components travelling at different speeds, arriving out of phase
- (c) Signal loss over distance
- (d) Crosstalk only

<details><summary>Answer</summary>

**(b) Different frequency components travelling at different speeds, arriving out of phase:** Attenuation is energy loss; noise is unwanted added energy (thermal, induced, crosstalk, impulse).
</details>

**72.** Noise caused by the random motion of electrons in a conductor is:
- (a) Impulse noise
- (b) Thermal (white) noise
- (c) Crosstalk
- (d) Echo

<details><summary>Answer</summary>

**(b) Thermal (white) noise:** It is always present and spread across all frequencies. Impulse noise comes in spikes, e.g. from lightning or power lines.
</details>

## B3. Line Coding and Block Coding

**73.** The main problems that a good line code avoids are:
- (a) High cost and weight
- (b) DC component and loss of synchronisation (long runs without transitions)
- (c) Packet loss
- (d) Routing loops

<details><summary>Answer</summary>

**(b) DC component and loss of synchronisation (long runs without transitions):** A DC component cannot pass through transformers, and long flat runs cause baseline wander and loss of clock recovery.
</details>

**74.** In **NRZ-I**, a bit 1 is represented by:
- (a) A positive voltage
- (b) An inversion (transition) at the start of the bit
- (c) No change
- (d) A mid-bit transition

<details><summary>Answer</summary>

**(b) An inversion (transition) at the start of the bit:** A 0 means no change. In NRZ-L, the voltage level itself encodes the bit.
</details>

**75.** ⭐ 🧮 10 Mbps Ethernet uses Manchester encoding. Its signal (baud) rate is:
- (a) 5 Mbaud
- (b) 10 Mbaud
- (c) 20 Mbaud
- (d) 40 Mbaud

<details><summary>Answer</summary>

**(c) 20 Mbaud:** Manchester always has a mid-bit transition, so up to 2 signal changes per bit: baud = 2 × bit rate. It is self-clocking but uses twice the bandwidth.
</details>

**76.** ⭐ The **scrambling** techniques B8ZS (North America) and HDB3 (Europe) are used with:
- (a) Manchester encoding
- (b) AMI (bipolar) encoding, to replace long strings of zeros
- (c) NRZ-I
- (d) QAM

<details><summary>Answer</summary>

**(b) AMI (bipolar) encoding, to replace long strings of zeros:** They insert deliberate "violations" so the receiver can keep its clock in sync without adding DC.
</details>

**77.** ⭐ 🧮 Fast Ethernet (100 Mbps) uses **4B/5B** block coding. The line rate becomes:
- (a) 100 Mbps
- (b) 120 Mbps
- (c) 125 Mbps
- (d) 200 Mbps

<details><summary>Answer</summary>

**(c) 125 Mbps:** Every 4 data bits become 5 code bits: 100 × 5/4 = 125 Mbps (25% overhead), so long zero runs never occur.
</details>

**78.** Gigabit Ethernet over fibre uses which block code?
- (a) 4B/5B
- (b) 8B/10B
- (c) 2B1Q
- (d) Manchester

<details><summary>Answer</summary>

**(b) 8B/10B:** 8B/10B adds 25% overhead (1.25 Gbaud for 1 Gbps). 10G and faster use 64B/66B.
</details>

**79.** 100Base-TX combines 4B/5B with which line code to reduce bandwidth?
- (a) Manchester
- (b) MLT-3
- (c) AMI
- (d) NRZ-L

<details><summary>Answer</summary>

**(b) MLT-3:** MLT-3 cycles through three levels (+, 0, −, 0), lowering the signal frequency.
</details>

**80.** The **2B1Q** line code, used in ISDN/DSL, sends:
- (a) 1 bit per signal element
- (b) 2 bits per signal element using 4 levels
- (c) 4 bits per element
- (d) Half a bit per element

<details><summary>Answer</summary>

**(b) 2 bits per signal element using 4 levels:** 2 Binary, 1 Quaternary: it halves the baud rate needed for a given bit rate.
</details>

**81.** **RZ (Return-to-Zero)** encoding has the disadvantage that:
- (a) It has no transitions
- (b) It needs two signal changes per bit and three voltage levels, so it uses more bandwidth
- (c) It cannot be used with fibre
- (d) It has a large DC component

<details><summary>Answer</summary>

**(b) It needs two signal changes per bit and three voltage levels, so it uses more bandwidth:** Manchester and differential Manchester replaced it.
</details>

## B4. Modulation and PCM

**82.** ⭐ Which digital-to-analog modulation is **most susceptible to noise**?
- (a) ASK
- (b) FSK
- (c) PSK
- (d) QAM with error correction

<details><summary>Answer</summary>

**(a) ASK:** Noise mostly affects amplitude, which is exactly what ASK varies. PSK and FSK are more robust.
</details>

**83.** ⭐ 🧮 A modem uses 64-QAM at 1000 baud. Its bit rate is:
- (a) 1000 bps
- (b) 6000 bps
- (c) 64,000 bps
- (d) 4000 bps

<details><summary>Answer</summary>

**(b) 6000 bps:** 64-QAM carries log₂ 64 = 6 bits per symbol: 6 × 1000.
</details>

**84.** A **constellation diagram** shows each signal element's:
- (a) Frequency and wavelength
- (b) Amplitude and phase (as I/Q points)
- (c) Bit rate
- (d) Error rate only

<details><summary>Answer</summary>

**(b) Amplitude and phase (as I/Q points):** Points far apart resist noise; dense constellations (256-QAM) need a high SNR.
</details>

**85.** 🧮 An AM radio station transmits audio of up to 5 kHz. The bandwidth of the AM signal is:
- (a) 5 kHz
- (b) 10 kHz
- (c) 15 kHz
- (d) 200 kHz

<details><summary>Answer</summary>

**(b) 10 kHz:** AM bandwidth = 2 × audio bandwidth. AM broadcast channels are 10 kHz apart; FM channels are 200 kHz apart.
</details>

**86.** The broadcast frequency band for **FM radio** is about:
- (a) 530–1700 kHz
- (b) 88–108 MHz
- (c) 2.4–2.5 GHz
- (d) 3–30 kHz

<details><summary>Answer</summary>

**(b) 88–108 MHz:** 530–1700 kHz is the AM (medium-wave) band; 2.4 GHz is Wi-Fi/Bluetooth.
</details>

**87.** **Delta modulation** differs from PCM in that it:
- (a) Uses 8 bits per sample
- (b) Sends only 1 bit per sample, indicating whether the signal went up or down
- (c) Uses no sampling
- (d) Is analog

<details><summary>Answer</summary>

**(b) Sends only 1 bit per sample, indicating whether the signal went up or down:** It is simpler but suffers slope-overload and granular noise.
</details>

**88.** 🧮 For a uniform n-bit quantiser, SQNR ≈ 6.02n + 1.76 dB. With 8-bit samples this is about:
- (a) 8 dB
- (b) 26 dB
- (c) 50 dB
- (d) 96 dB

<details><summary>Answer</summary>

**(c) 50 dB:** 6.02 × 8 + 1.76 ≈ 49.9 dB. Each extra bit adds about 6 dB; 16-bit CD audio gives about 98 dB.
</details>

**89.** AM, FM and PM are examples of:
- (a) Digital-to-digital conversion
- (b) Analog-to-analog conversion (modulation)
- (c) Analog-to-digital conversion
- (d) Digital-to-analog conversion

<details><summary>Answer</summary>

**(b) Analog-to-analog conversion (modulation):** Digital-to-analog conversion uses ASK, FSK, PSK and QAM; analog-to-digital uses PCM and DM.
</details>

## B5. Multiplexing, Spread Spectrum and Multiple Access

**90.** 🧮 Five 100 kHz channels are multiplexed with FDM, with 10 kHz guard bands between them. The minimum link bandwidth is:
- (a) 500 kHz
- (b) 540 kHz
- (c) 550 kHz
- (d) 600 kHz

<details><summary>Answer</summary>

**(b) 540 kHz:** 5 × 100 + 4 guard bands × 10 = 540 kHz. Five channels need only four gaps between them.
</details>

**91.** 🧮 Three 1 kbps sources are multiplexed with synchronous TDM, 1 bit per slot. The frame duration is:
- (a) 1/3 ms
- (b) 1 ms
- (c) 3 ms
- (d) 1 s

<details><summary>Answer</summary>

**(b) 1 ms:** The frame rate equals each source's rate (1000 frames/s), so each frame lasts 1 ms. Each output bit lasts 1/3 ms (the link runs at 3 kbps).
</details>

**92.** ⭐ The **E1** line (used in Bangladesh and Europe) carries 32 channels of 64 kbps. Its rate is:
- (a) 1.544 Mbps
- (b) 2.048 Mbps
- (c) 44.736 Mbps
- (d) 64 kbps

<details><summary>Answer</summary>

**(b) 2.048 Mbps:** 32 × 64 = 2048 kbps (30 voice channels plus framing and signalling). T1 in North America = 1.544 Mbps.
</details>

**93.** In TDM, **pulse stuffing** is used when:
- (a) Signals are analog
- (b) The input sources have data rates that are not integer multiples of each other
- (c) Guard bands are needed
- (d) Light is used

<details><summary>Answer</summary>

**(b) The input sources have data rates that are not integer multiples of each other:** Dummy bits make the rates align. Multi-slotting handles rates that are integer multiples.
</details>

**94.** ⭐ Bluetooth uses which spread-spectrum technique?
- (a) DSSS
- (b) FHSS (Frequency Hopping Spread Spectrum)
- (c) OFDM only
- (d) TDMA only

<details><summary>Answer</summary>

**(b) FHSS (Frequency Hopping Spread Spectrum):** It hops 1600 times a second across 79 channels at 2.4 GHz. 802.11b uses DSSS; GPS and CDMA use code spreading.
</details>

**95.** ⭐ **OFDM** is the modulation and multiplexing scheme used in:
- (a) Old analog TV
- (b) Wi-Fi (802.11a/g/n/ac/ax), 4G LTE and 5G
- (c) RS-232
- (d) Telegraph

<details><summary>Answer</summary>

**(b) Wi-Fi (802.11a/g/n/ac/ax), 4G LTE and 5G:** It splits the channel into many closely spaced orthogonal subcarriers, which resists multipath fading.
</details>

**96.** Splitting a high-rate stream across **several** lower-rate links is called:
- (a) Multiplexing
- (b) Inverse multiplexing
- (c) Demultiplexing
- (d) Modulation

<details><summary>Answer</summary>

**(b) Inverse multiplexing:** It is used to bond several E1 lines or LTE carriers.
</details>

**97.** 🧮 SDH's basic level **STM-1** runs at:
- (a) 51.84 Mbps
- (b) 155.52 Mbps
- (c) 622.08 Mbps
- (d) 2.048 Mbps

<details><summary>Answer</summary>

**(b) 155.52 Mbps:** SONET's STS-1 = 51.84 Mbps; STS-3/STM-1 = 155.52 Mbps; STM-4 = 622.08 Mbps.
</details>

**98.** Classic 2G **GSM** shares each carrier among users by:
- (a) FDMA only
- (b) TDMA on top of FDMA (8 time slots per 200 kHz carrier)
- (c) CDMA
- (d) OFDMA

<details><summary>Answer</summary>

**(b) TDMA on top of FDMA (8 time slots per 200 kHz carrier):** 3G WCDMA uses CDMA; 4G LTE uses OFDMA downlink.
</details>

## B6. Transmission Media and Wireless

**99.** ⭐ **Single-mode** fibre, compared with multimode fibre:
- (a) Has a wider core and is used for short distances
- (b) Has a very narrow core (~9 μm), uses a laser and supports the longest distances with least dispersion
- (c) Uses LEDs only
- (d) Carries electricity

<details><summary>Answer</summary>

**(b) Has a very narrow core (~9 μm), uses a laser and supports the longest distances with least dispersion:** Multimode fibre (50–62.5 μm core, LED or VCSEL source) suits short building links; modal dispersion limits its distance.
</details>

**100.** Which UTP category is rated for **10 Gbps up to 100 m**?
- (a) Cat 5
- (b) Cat 5e
- (c) Cat 6
- (d) Cat 6a

<details><summary>Answer</summary>

**(d) Cat 6a:** Cat 5e supports 1 Gbps; Cat 6 supports 10 Gbps only up to about 55 m.
</details>

**101.** **Infrared** communication:
- (a) Penetrates walls easily
- (b) Is short-range, line-of-sight and blocked by walls (TV remotes)
- (c) Is used for satellite links
- (d) Uses 2.4 GHz

<details><summary>Answer</summary>

**(b) Is short-range, line-of-sight and blocked by walls (TV remotes):** Radio waves (3 kHz–1 GHz) are omnidirectional and penetrate walls; microwaves (1–300 GHz) are directional and need line of sight.
</details>

**102.** Wi-Fi and Bluetooth operate in the unlicensed ______ band.
- (a) 900 MHz GSM
- (b) 2.4 GHz (and 5 GHz) ISM
- (c) 88–108 MHz
- (d) 12 GHz Ku

<details><summary>Answer</summary>

**(b) 2.4 GHz (and 5 GHz) ISM:** ISM = Industrial, Scientific and Medical. Microwave ovens also use 2.4 GHz, which causes interference.
</details>

**103.** **Sky-wave** propagation (long-distance HF radio) works by:
- (a) Travelling straight in line of sight
- (b) Reflecting off the ionosphere
- (c) Following the Earth's surface
- (d) Passing through fibre

<details><summary>Answer</summary>

**(b) Reflecting off the ionosphere:** Ground waves follow the Earth's curve (low frequencies); line-of-sight is used for VHF and above (microwave, satellite).
</details>

**104.** ⭐ **Bangabandhu Satellite-1**, Bangladesh's first communication satellite, was launched in:
- (a) 2016
- (b) 2018
- (c) 2020
- (d) 2022

<details><summary>Answer</summary>

**(b) 2018:** It was launched in May 2018 on a SpaceX Falcon 9 into geostationary orbit at 119.1° E. It provides DTH TV, broadcasting and backhaul.
</details>

**105.** GPS satellites orbit in ______, while Starlink uses ______.
- (a) GEO; MEO
- (b) MEO; LEO
- (c) LEO; GEO
- (d) GEO; LEO

<details><summary>Answer</summary>

**(b) MEO; LEO:** GEO (~36,000 km) appears fixed in the sky but has high delay; LEO (~550 km) gives low latency but needs many satellites.
</details>

**106.** 4G service was launched commercially in Bangladesh in:
- (a) 2013
- (b) 2018
- (c) 2021
- (d) 2010

<details><summary>Answer</summary>

**(b) 2018:** 4G began in February 2018 (3G in 2012–13). Teletalk ran the first 5G trial in December 2021.
</details>

**107.** ⭐ 4G LTE differs from 3G mainly in that it:
- (a) Is analog
- (b) Is an all-IP network using OFDMA, with voice carried as VoLTE
- (c) Uses only circuit switching
- (d) Cannot carry video

<details><summary>Answer</summary>

**(b) Is an all-IP network using OFDMA, with voice carried as VoLTE:** 1G = analog (AMPS); 2G = digital voice and SMS (GSM); 3G = mobile data (UMTS/WCDMA); 5G = eMBB, URLLC and massive IoT.
</details>

**108.** In the name **100Base-FX**, the parts mean:
- (a) 100 Mbps, baseband, fibre
- (b) 100 m, broadband, coax
- (c) 100 users, baseband, twisted pair
- (d) 100 Gbps, broadband, fibre

<details><summary>Answer</summary>

**(a) 100 Mbps, baseband, fibre:** 10Base-T = 10 Mbps baseband over twisted pair; 10Base5 = thick coax (500 m segments).
</details>

**109.** Total internal reflection in fibre needs light to hit the core-cladding boundary at:
- (a) Any angle
- (b) An angle greater than the critical angle, with the core's refractive index higher than the cladding's
- (c) An angle less than the critical angle
- (d) 90° exactly

<details><summary>Answer</summary>

**(b) An angle greater than the critical angle, with the core's refractive index higher than the cladding's:** Below the critical angle, the light refracts out of the core.
</details>

## B7. Error Detection and Correction

**110.** ⭐ 🧮 Data `1101` is sent with CRC generator `1011` (x³ + x + 1). The transmitted codeword is:
- (a) 1101000
- (b) 1101001
- (c) 1101011
- (d) 1101100

<details><summary>Answer</summary>

**(b) 1101001:** Append 3 zeros (1101000) and divide by 1011 using XOR: the remainder is 001, which replaces the zeros.
</details>

**111.** ⭐ 🧮 Using 4-bit one's-complement arithmetic, the checksum of the numbers 7, 11, 12, 0, 6 is:
- (a) 6
- (b) 9
- (c) 15
- (d) 36

<details><summary>Answer</summary>

**(b) 9:** Sum = 36 = 10 0100₂. Wrap the carries: 0100 + 0010 = 6. Checksum = complement = 15 − 6 = 9.
</details>

**112.** 🧮 The code {000, 011, 101, 110} has minimum Hamming distance:
- (a) 1
- (b) 2
- (c) 3
- (d) 0

<details><summary>Answer</summary>

**(b) 2:** Every pair differs in exactly 2 bits, so it detects 1-bit errors (d − 1) but corrects none (⌊(d − 1)/2⌋ = 0).
</details>

**113.** 🧮 A Hamming code protects 7 data bits. The minimum number of check bits r is:
- (a) 3
- (b) 4
- (c) 5
- (d) 7

<details><summary>Answer</summary>

**(b) 4:** Need 2ʳ ≥ m + r + 1. With r = 4, 16 ≥ 12 holds; with r = 3, 8 < 11 fails. Codeword = 11 bits.
</details>

**114.** 🧮 The Hamming distance between `10111` and `10010` is:
- (a) 1
- (b) 2
- (c) 3
- (d) 4

<details><summary>Answer</summary>

**(b) 2:** XOR = 00101, which has two 1s.
</details>

**115.** The **code rate** of a Hamming(7,4) code is:
- (a) 7/4
- (b) 4/7
- (c) 3/7
- (d) 1

<details><summary>Answer</summary>

**(b) 4/7:** Code rate = k/n = data bits / total bits. Lower rate means more redundancy.
</details>

**116.** **Reed-Solomon** codes are widely used in:
- (a) Ethernet headers
- (b) CDs, DVDs, QR codes and DVB
- (c) IPv4 checksums
- (d) ASCII

<details><summary>Answer</summary>

**(b) CDs, DVDs, QR codes and DVB:** They are strong burst-error correctors because they work on symbols (bytes) rather than bits.
</details>

**117.** A weakness of the simple Internet checksum is that it **cannot** detect:
- (a) Single-bit errors
- (b) Two 16-bit words being swapped in order
- (c) Any errors
- (d) Odd numbers of errors

<details><summary>Answer</summary>

**(b) Two 16-bit words being swapped in order:** Addition is commutative, so reordering gives the same sum. CRC detects this.
</details>

**118.** The 32-bit FCS at the end of an Ethernet frame is a:
- (a) Parity bit
- (b) CRC-32
- (c) Hamming code
- (d) MD5 hash

<details><summary>Answer</summary>

**(b) CRC-32:** A frame whose CRC fails is silently discarded at the receiver; higher layers handle the loss.
</details>

**119.** ⭐ A **cyclic** code has the property that:
- (a) Every codeword is all ones
- (b) Any cyclic shift (rotation) of a codeword is also a codeword
- (c) It uses no redundancy
- (d) It needs a checksum

<details><summary>Answer</summary>

**(b) Any cyclic shift (rotation) of a codeword is also a codeword:** CRCs are cyclic codes, so polynomial division with shift registers implements them cheaply in hardware.
</details>

## B8. Previous-Exam Questions

Questions from the **49th BCS Computer Science (2025)** paper. Already in this bank: guided (wired) media (Q37), synchronous TDM (Q33).

**120.** ⭐ 📜 During a telephone conversation, the communication mode is: *(49th BCS CS 2025)*
- (a) Simplex
- (b) Full-duplex
- (c) Half-duplex
- (d) Multiplex

<details><summary>Answer</summary>

**(b) Full-duplex:** Both parties can talk and listen at the same time. A walkie-talkie is half-duplex; TV broadcast is simplex.
</details>

**121.** 📜 ______ combines several signals on one medium by giving each a different **time slot**. *(49th BCS CS 2025)*
- (a) FDM
- (b) TDM
- (c) WDM
- (d) SDM

<details><summary>Answer</summary>

**(b) TDM:** Time Division Multiplexing; FDM divides by frequency and WDM by light wavelength.
</details>

**122.** 📜 Which is a **guided** transmission medium? *(49th BCS CS 2025)*
- (a) Radio wave
- (b) Microwave
- (c) Coaxial cable
- (d) Infrared

<details><summary>Answer</summary>

**(c) Coaxial cable:** Guided media: twisted pair, coaxial cable, optical fibre. Radio, microwave and infrared are unguided (wireless).
</details>
