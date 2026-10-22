# 📡 Data Communication: Question Bank for Bangladesh Bank AD (ICT)

> **Syllabus basis (from `wholesyllabus.png`, Topic 5):** Analog and Digital Signals · Transmission Modes · Serial vs Parallel Transmission · Synchronous vs Asynchronous Transmission · Bandwidth, Throughput, Latency · Attenuation, Noise, Modulation · Multiplexing (FDM, TDM, WDM) · Transmission Media · Error Detection, CRC, Checksum · Hamming Code
> (Reference texts: Behrouz A. Forouzan *Data Communications and Networking*; William Stallings *Data and Computer Communications*)
>
> **How to use:** Part A is the MCQ (Preliminary) bank. Click **Answer** to check yourself. Part B is the Written / Problem-solving bank with full model answers. Part C is a cheat sheet for the night before.
>
> ⭐ = very frequently asked  |  🧮 = numerical / trace problem (written exam favourite)
>
> 🔗 **Already covered in `04 - Computer Networking/Networking_Exam_Questions.md`, not repeated here:** media/encoding/multiplexing MCQs (A2, Q14–25), error/flow-control MCQs (A3, Q26–37), and worked problems for CRC (Q16), Hamming code (Q17), Internet checksum (Q18), bit stuffing (Q19), ARQ efficiency (Q20), delays and bandwidth-delay product (Q21), Nyquist and Shannon (Q22). This file adds the remaining syllabus items and fresh practice.

---

## 📑 Table of Contents

- [Part A: MCQ (Preliminary)](#part-a-mcq-preliminary)
  - [A1. Signals: Analog, Digital, Periodic, Composite](#a1-signals-analog-digital-periodic-composite)
  - [A2. Transmission Modes, Serial/Parallel, Sync/Async](#a2-transmission-modes-serialparallel-syncasync)
  - [A3. Bandwidth, Throughput, Latency, Impairments](#a3-bandwidth-throughput-latency-impairments)
  - [A4. Encoding and Modulation](#a4-encoding-and-modulation)
  - [A5. Multiplexing and Transmission Media](#a5-multiplexing-and-transmission-media)
  - [A6. Error Detection and Correction](#a6-error-detection-and-correction)
- [Part B: Written & Problem-Solving Questions](#part-b-written--problem-solving-questions)
- [Part C: Last-Minute Cheat Sheet](#part-c-last-minute-cheat-sheet)

---

# Part A: MCQ (Preliminary)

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

# Part B: Written & Problem-Solving Questions

> 💡 **Written exam tip:** For numerical problems, **write the formula first**, then substitute values and give units. For encoding questions, draw the waveform on a time grid with one column per bit.

---

### Q1. ⭐⭐⭐ Differentiate analog and digital signals. Why is digital transmission preferred?

| Point | Analog signal | Digital signal |
|---|---|---|
| Values | Continuous, infinite | Discrete, finite levels |
| Waveform | Sine-wave based | Square-wave (pulses) |
| Described by | Amplitude, frequency, phase | Bit rate, bit interval, levels |
| Noise effect | Noise accumulates; cannot be removed | Regenerated by repeaters; noise removed |
| Bandwidth | Lower | Higher (theoretically infinite for perfect square wave) |
| Error detection/correction | Difficult | Easy (parity, CRC, Hamming) |
| Security | Harder to encrypt | Easy to encrypt |
| Examples | Human voice, old telephone, AM/FM radio | Computer data, digital TV, 4G/5G, Ethernet |

**Why digital is preferred:** noise immunity (regeneration instead of amplification), error control, encryption, multiplexing of voice/video/data on one network (integration), cheaper digital ICs, easier storage and processing.

**Amplifier vs repeater:** an amplifier boosts both signal and noise (analog); a repeater (regenerator) recreates a clean digital signal.

---

### Q2. ⭐⭐⭐ Explain transmission modes (simplex, half-duplex, full-duplex).

```
Simplex:        A ───────────────►  B           (one direction only)

Half-duplex:    A ───────────────►  B
                A ◄───────────────  B           (both directions, one at a time)

Full-duplex:    A ◄══════════════►  B           (both directions simultaneously)
```

| Point | Simplex | Half-duplex | Full-duplex |
|---|---|---|---|
| Direction | One way | Two-way, alternately | Two-way, simultaneously |
| Channel capacity use | Entire capacity one way | Entire capacity in one direction at a time | Shared/split (or two separate channels) |
| Performance | Lowest | Medium | Highest |
| Example | Keyboard → CPU, TV broadcast, radio | Walkie-talkie, CB radio, hub-based Ethernet (CSMA/CD) | Telephone, switched Ethernet, mobile phone call |

---

### Q3. ⭐⭐⭐ Differentiate serial and parallel transmission; synchronous and asynchronous transmission.

**Serial vs Parallel:**
```
Parallel (8 wires):          Serial (1 wire):
 bit0 ──────►                 ──► 1 0 1 1 0 0 1 0 ──►
 bit1 ──────►
  …
 bit7 ──────►
```

| Point | Serial | Parallel |
|---|---|---|
| Bits per clock | 1 | n (e.g. 8, 16, 32) |
| Wires | 1 (+ ground) | n |
| Cost | Low | High |
| Distance | Long | Short (skew, crosstalk) |
| Speed | Historically slower; now very fast (high clock rates) | Fast for short distances |
| Examples | USB, SATA, PCIe, Ethernet, RS-232 | Old printer port (Centronics), PATA/IDE, internal CPU buses |

**Synchronous vs Asynchronous serial:**
```
Asynchronous:  idle 1111 [0|D0…D7|1] 1111 gap [0|D0…D7|1] …   (start/stop per byte)
Synchronous:   [flag/preamble][ byte byte byte byte … ][CRC][flag]  (continuous frame)
```

| Point | Asynchronous | Synchronous |
|---|---|---|
| Timing | Per character, via start & stop bits | Shared clock or clock embedded in signal |
| Overhead | High (2+ bits per byte) | Low (header/trailer per frame) |
| Gaps | Variable gaps between bytes | No gaps within a frame |
| Speed / efficiency | Lower | Higher |
| Cost | Cheap, simple | More complex hardware |
| Examples | Keyboard, RS-232/UART, mouse | HDLC, Ethernet, SONET, SPI/I²C (clocked) |

🧮 **Efficiency example:** send 1000 bytes.
- Async (1 start + 8 data + 1 stop): 10,000 bits on the line → efficiency 80%.
- Sync (frame = 8-byte header + 1000 data + 4-byte CRC): 8096 bits → efficiency ≈ 98.8%.

---

### Q4. ⭐⭐⭐ 🧮 Bandwidth, throughput and latency problems.

**(a) Throughput:** a network with 10 Mbps bandwidth passes an average of 12,000 frames per minute, each 10,000 bits.\
Throughput = 12,000 × 10,000 / 60 = **2 Mbps** (only one-fifth of the bandwidth).

**(b) Latency:** a 5 MB message (4 × 10⁷ bits) is sent over a 1 Gbps link 3000 km long (speed 2 × 10⁸ m/s). Ignore queuing and processing.
- Propagation = 3 × 10⁶ / 2 × 10⁸ = **15 ms**
- Transmission = 4 × 10⁷ / 10⁹ = **40 ms**
- Latency = **55 ms**

**(c) Bandwidth-delay product:** link 100 Mbps, one-way delay 20 ms → 10⁸ × 0.02 = **2 × 10⁶ bits** can be "in the pipe" (the window a sender needs to keep the link full).

**(d) Wavelength:** a 2 GHz signal in free space: λ = c / f = 3 × 10⁸ / 2 × 10⁹ = **0.15 m**.

---

### Q5. ⭐⭐ 🧮 Explain attenuation, distortion and noise. Solve decibel problems.

| Impairment | Cause | Effect | Remedy |
|---|---|---|---|
| **Attenuation** | Energy loss in the medium (resistance, absorption) | Weaker signal with distance | Amplifiers (analog), repeaters (digital) |
| **Distortion** | Different frequency components travel at different speeds / delays | Signal shape changes | Equalizers, proper bandwidth |
| **Noise** | Thermal, induced, crosstalk, impulse | Corrupts bits, lowers SNR | Shielding, twisting, filtering, error control |

**Decibel:** dB = 10 log₁₀(P₂ / P₁) (power), = 20 log₁₀(V₂ / V₁) (voltage).

🧮 **(a)** A signal travels through a cable with −3 dB loss, an amplifier with +7 dB gain, and another cable with −3 dB loss. Net = −3 + 7 − 3 = **+1 dB** (dB values add along a path).

🧮 **(b)** Cable loss is 0.3 dB/km. Signal power at the start is 2 mW. Power after 5 km?\
Loss = 1.5 dB → P₂ = 2 × 10^(−0.15) = 2 × 0.708 ≈ **1.42 mW**.

🧮 **(c)** SNR = 36 dB → SNR = 10^3.6 ≈ **3981**.

---

### Q6. ⭐⭐⭐ 🧮 Draw the line-coding waveforms for 01001110 (NRZ-L, NRZ-I, RZ, Manchester, Differential Manchester, AMI).

Convention: NRZ-L 0 = high, 1 = low (Forouzan) or the reverse; state your convention. Below: **1 = high, 0 = low**.

```
Bit:            0     1     0     0     1     1     1     0
               ─────┬─────┬─────┬─────┬─────┬─────┬─────┬─────
NRZ-L          ____  ‾‾‾‾  ____  ____  ‾‾‾‾  ‾‾‾‾  ‾‾‾‾  ____
               (level = bit value)

NRZ-I          ____  ‾‾‾‾  ‾‾‾‾  ‾‾‾‾  ____  ‾‾‾‾  ____  ____
               (invert at the start of every 1; 0 = no change; start low)

RZ (polar)     -_    +_    -_    -_    +_    +_    +_    -_
               (positive for 1, negative for 0, returns to 0 mid-bit)

Manchester     ‾|_   _|‾   ‾|_   ‾|_   _|‾   _|‾   _|‾   ‾|_
(IEEE 802.3)   (0 = high→low, 1 = low→high transition at mid-bit)

AMI            0     +     0     0     −     +     −     0
               (0 = zero voltage, 1 = alternating + / −)
```

| Scheme | Transitions for sync | DC component | Bandwidth | Use |
|---|---|---|---|---|
| NRZ-L | Poor for long runs | Yes | Lowest (N/2) | Short links, RS-232 (polar) |
| NRZ-I | Good for 1s, poor for long 0s | Yes | N/2 | USB (NRZI with bit stuffing), 4B/5B |
| RZ | Every bit | Reduced | 2× NRZ | Rarely used |
| Manchester | Every bit (self-clocking) | None | 2× NRZ | 10 Mbps Ethernet |
| Differential Manchester | Every bit | None | 2× NRZ | Token Ring |
| AMI | On 1s | None | N/2 | T1 lines (with B8ZS) |

---

### Q7. ⭐⭐⭐ Explain ASK, FSK, PSK and QAM with diagrams. Compare them.

```
Data:       1        0        1        1
ASK:      ∿∿∿∿     ______    ∿∿∿∿     ∿∿∿∿        amplitude on/off
FSK:      ∿∿∿∿     ∿ ∿ ∿     ∿∿∿∿     ∿∿∿∿        high f for 1, low f for 0
BPSK:     ∿∿∿∿     ∾∾∾∾      ∿∿∿∿     ∿∿∿∿        phase 0° for 1, 180° for 0
```

| Technique | Varies | Bits/symbol | Noise immunity | Bandwidth efficiency | Use |
|---|---|---|---|---|---|
| ASK (OOK) | Amplitude | 1 | Poor | Moderate | Optical fiber (on/off), RFID |
| FSK | Frequency | 1 (BFSK) | Good | Poor (needs more bandwidth) | Old modems, caller ID, Bluetooth (GFSK) |
| PSK (BPSK, QPSK, 8-PSK) | Phase | 1, 2, 3 | Very good | Good | Wi-Fi, satellite, RFID |
| QAM (16, 64, 256…) | Amplitude + phase | 4, 6, 8… | Lower at high orders (needs good SNR) | Highest | Wi-Fi, 4G/5G, cable modems, DSL |

**Bandwidth for ASK/PSK:** B = (1 + d) × S, where S = baud rate and d = 0–1 (filtering factor).

🧮 **Example:** 16-QAM with 2400 baud → bit rate = 2400 × log₂ 16 = **9600 bps**.

**Constellation diagram (QPSK):** four points at 45°, 135°, 225°, 315° representing 00, 01, 11, 10 (Gray coded).

---

### Q8. ⭐⭐⭐ 🧮 Explain FDM, TDM and WDM. Solve a multiplexing problem.

```
FDM:  Ch1 ─┐ f1                         TDM:  A ─┐
      Ch2 ─┼► [MUX] ══ f1|g|f2|g|f3 ══►       B ─┼► [MUX] ═ A B C | A B C | … ═►
      Ch3 ─┘ f3     (g = guard band)          C ─┘        frame   frame

WDM:  λ1 ─┐
      λ2 ─┼► [Prism/combiner] ══ fiber ══ [Prism/splitter] ─► λ1, λ2, λ3
      λ3 ─┘
```

| Point | FDM | TDM | WDM |
|---|---|---|---|
| Resource divided | Frequency (bandwidth) | Time | Wavelength (light) |
| Signal type | Analog | Digital (or digitized analog) | Optical |
| Separation | Guard bands | Time slots (+ framing bits) | Different λ |
| Medium | Coax, radio | Copper, fiber | Optical fiber |
| Example | AM/FM radio, cable TV, 1G cellular | T1/E1, SONET/SDH, GSM (with FDM) | DWDM backbone, submarine cables |

🧮 **(a) FDM:** five 100 kHz channels are multiplexed with 10 kHz guard bands between them. Minimum link bandwidth = 5 × 100 + 4 × 10 = **540 kHz**.

🧮 **(b) Synchronous TDM:** four channels, each 250 characters/s (8 bits each), one character per slot, plus 1 framing bit per frame.
- Frame rate = 250 frames/s
- Bits per frame = 4 × 8 + 1 = 33
- Link rate = 250 × 33 = **8250 bps**
- Each slot (one character) lasts 8 / 8250 s ≈ 0.97 ms

🧮 **(c) Interleaving with different rates (pulse stuffing):** sources at 2, 4 and 4 kbps on synchronous TDM using 1 bit per slot → treat the 4 kbps sources as two 2 kbps channels → 5 slots per frame at 2000 frames/s → **10 kbps** link.

---

### Q9. ⭐⭐⭐ Compare transmission media: twisted pair, coaxial cable and optical fiber; unguided media.

| Point | Twisted pair (UTP/STP) | Coaxial | Optical fiber |
|---|---|---|---|
| Signal | Electrical | Electrical | Light |
| Structure | Two insulated copper wires twisted | Central conductor, insulator, braided shield, jacket | Glass/plastic core, cladding, jacket |
| Bandwidth | Lowest (up to ~2 GHz for Cat 8) | Medium (~1 GHz) | Highest (THz) |
| Distance | ~100 m per segment (Ethernet) | ~500 m | Many km (single-mode > 100 km with amplifiers) |
| EMI | Susceptible (STP better) | Better (shielded) | Immune |
| Security | Easy to tap | Moderate | Very hard to tap |
| Cost / installation | Cheapest, easiest | Medium | Expensive, needs skilled splicing |
| Weight | Light | Heavy | Lightest |
| Use | LAN, telephone | Cable TV, old Ethernet (10BASE2/5), CCTV | Backbones, data centers, FTTH, submarine cables |

**Ethernet categories:** Cat 5e (1 Gbps), Cat 6 (1 Gbps; 10 Gbps up to 55 m), Cat 6A (10 Gbps, 100 m), Cat 8 (25/40 Gbps, 30 m). Connector RJ-45.

**Unguided media:**

| Type | Frequency | Characteristics | Use |
|---|---|---|---|
| Radio waves | 3 kHz – 1 GHz | Omnidirectional, penetrate walls | AM/FM radio, TV, paging |
| Microwaves | 1 – 300 GHz | Unidirectional, line of sight | Cellular, satellite, Wi-Fi, point-to-point links |
| Infrared | 300 GHz – 400 THz | Short range, no wall penetration | TV remotes, IrDA |

---

### Q10. ⭐⭐⭐ 🧮 CRC: Data = 110101, generator = 101. Find the codeword, and check a received word.

(Further CRC, Hamming and checksum examples are in the Networking notes Q16–Q18.)

**Step 1:** generator degree = 2 → append **two 0s**: 11010100

**Step 2:** modulo-2 division by 101:
```
        111011        ← quotient (not needed)
      ________
101 ) 11010100
      101
      ---
       111
       101
       ---
        100
        101
        ---
         011
         000
         ---
          110
          101
          ---
           110
           101
           ---
            11    ← remainder
```

**Step 3:** codeword = data + remainder = 110101 **11** = **11010111**

**Check at receiver:** divide 11010111 by 101 → remainder **00** → accept.\
If the received word were 11000111 (bit error), dividing by 101 gives a non-zero remainder → **reject**.

---

### Q11. ⭐⭐ 🧮 Hamming code: Encode 1101 (Hamming (7,4), even parity), then find the error in a received word.

Positions 1–7; parity bits at 1, 2, 4; data bits D3 D5 D6 D7 = 1, 1, 0, 1.

| Position | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|---|---|---|---|---|---|---|---|
| Bit | P1 | P2 | D | P4 | D | D | D |
| Value | ? | ? | 1 | ? | 1 | 0 | 1 |

- P1 covers 1, 3, 5, 7: 1 + 1 + 1 = 3 (odd) → **P1 = 1**
- P2 covers 2, 3, 6, 7: 1 + 0 + 1 = 2 (even) → **P2 = 0**
- P4 covers 4, 5, 6, 7: 1 + 0 + 1 = 2 (even) → **P4 = 0**

**Codeword (positions 1→7): 1 0 1 0 1 0 1**

**Received:** 1 0 1 0 **0** 0 1 (position 5 flipped)
- C1 (1, 3, 5, 7): 1 + 1 + 0 + 1 = 3 → odd → **1**
- C2 (2, 3, 6, 7): 0 + 1 + 0 + 1 = 2 → even → **0**
- C4 (4, 5, 6, 7): 0 + 0 + 0 + 1 = 1 → odd → **1**

Syndrome C4 C2 C1 = **101 = 5** → bit 5 is wrong → flip it → 1010101 ✔.

**Redundant bits formula:** 2ʳ ≥ m + r + 1. For m = 4 → r = 3; for m = 8 → r = 4 (12-bit code).

---

### Q12. ⭐⭐ Compare error-detection methods: parity, 2-D parity, checksum, CRC.

| Method | Redundancy | Detects | Misses | Complexity | Used in |
|---|---|---|---|---|---|
| Simple parity | 1 bit | All odd-number bit errors | Any even number of errors | Very low | Memory, UART |
| 2-D parity | Row + column parity bits | All 1-, 2-, 3-bit errors; can correct 1 | Some 4-bit (rectangle) errors | Low | Older storage |
| Checksum (one's complement) | 16 bits | Most errors | Errors that cancel (e.g. word swaps) | Low (software) | IP, TCP, UDP headers |
| CRC | r bits (e.g. 32) | All bursts ≤ r, all odd errors (if x + 1 is a factor), most longer bursts | Very rare | Moderate (fast in hardware) | Ethernet, Wi-Fi, HDLC, disks, ZIP |
| Hamming code | r bits with 2ʳ ≥ m + r + 1 | Detects 2, corrects 1 (d_min = 3) | Multiple-bit errors | Moderate | ECC memory |

**Detection vs correction:** detection only tells that an error occurred (then retransmit via ARQ); correction locates and fixes it at the receiver (FEC). Correction needs more redundancy: to correct t errors, d_min ≥ 2t + 1; to detect s errors, d_min ≥ s + 1.

---

# Part C: Last-Minute Cheat Sheet

- **Signal basics:** f = 1/T; λ = v/f; bandwidth = f_high − f_low; bits per level = log₂ L; bit rate = baud × log₂ L.
- **Analog** (continuous) vs **digital** (discrete). Digital is regenerated by repeaters; analog noise accumulates through amplifiers.
- **Modes:** simplex (keyboard, TV), half-duplex (walkie-talkie), full-duplex (telephone).
- **Serial** (1 wire, long distance: USB, SATA, PCIe) vs **parallel** (n wires, short distance, skew).
- **Async:** start bit 0 + data + stop bit 1; efficiency 8/10 = 80%. **Sync:** continuous frames, clock shared, more efficient. **Isochronous:** constant rate.
- **Delays:** propagation = d / v; transmission = L / R; latency = propagation + transmission + queuing + processing. Bandwidth-delay product = R × delay.
- **Throughput ≤ bandwidth.** Jitter = delay variation.
- **Impairments:** attenuation (dB loss; amplifiers/repeaters), distortion (equalizers), noise (thermal, induced, crosstalk, impulse).
- **dB** = 10 log₁₀(P₂/P₁). −3 dB = half power. dB values add along a path. SNR_dB = 10 log₁₀ SNR.
- **Nyquist (noiseless):** C = 2B log₂ L. **Shannon (noisy):** C = B log₂(1 + SNR). (Worked in Networking Q22.)
- **Nyquist sampling:** fs ≥ 2 f_max; voice 4 kHz → 8000 samples/s × 8 bits = 64 kbps. PCM = sample → quantize → encode.
- **Conversions:** D→D line coding; A→D PCM/delta modulation; D→A ASK/FSK/PSK/QAM; A→A AM/FM/PM.
- **Line codes:** NRZ-L, NRZ-I (invert on 1), RZ, Manchester (mid-bit transition; 10 Mbps Ethernet), Differential Manchester (Token Ring), AMI (T1, alternating 1s), B8ZS/HDB3 (zero-run scrambling), 4B/5B, 8B/10B.
- **Modulation:** ASK (amplitude, noise-prone), FSK (frequency, more bandwidth), PSK (phase), QAM (amplitude + phase; 16-QAM = 4 bits/symbol).
- **Multiplexing:** FDM (frequency + guard bands; radio/TV), TDM (time slots; synchronous vs statistical), WDM (light wavelengths; fiber), CDM (codes; CDMA).
- **T1** = 24 × 64 kbps + 8 kbps = 1.544 Mbps. **E1** = 32 × 64 kbps = 2.048 Mbps.
- **Guided:** twisted pair (UTP/STP, RJ-45, 100 m), coaxial (cable TV), fiber (total internal reflection, EMI-immune; multimode vs single-mode).
- **Unguided:** radio (omnidirectional), microwave (line-of-sight), infrared (short range). GEO satellite ≈ 36,000 km, ~240 ms one way.
- **Errors:** single-bit vs burst. Parity (odd errors only), 2-D parity, checksum (one's complement; IP/TCP/UDP), CRC (polynomial division; Ethernet CRC-32), Hamming (corrects 1 bit).
- **Hamming distance:** detect s errors → d_min ≥ s + 1; correct t errors → d_min ≥ 2t + 1. Redundant bits: 2ʳ ≥ m + r + 1.
- **CRC:** append degree-many zeros, divide modulo-2 (XOR), remainder = CRC; receiver remainder 0 → accept.
- **FEC** (correct at receiver; Reed-Solomon, LDPC) vs **ARQ** (retransmit; Stop-and-Wait, Go-Back-N, Selective Repeat).
