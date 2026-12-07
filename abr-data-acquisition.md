# Open-Source Tools for Recording Auditory Brainstem Response

*Undergraduate Research Scholar · Speech Processing and Auditory Neuroscience (SPAN) Lab · University of Wisconsin–Madison · 2025–2026*

**Embedded Data Acquisition, Precision Timing, and Digital Signal Processing**

## The Problem

Auditory brainstem responses are low-amplitude electrical signals generated within milliseconds of an acoustic stimulus. Recording them requires reliable data acquisition, precise stimulus synchronization, and signal processing to recover responses from background noise.

The project's goal was to develop an affordable, open-source alternative to proprietary ABR acquisition systems.

## System Architecture
```mermaid
flowchart TD
    E[Python Stimulus Engine] --> F[Acoustic Stimulus]
    F --> A[Biosignal Response]
    A --> B[ADS1299 ADC]
    B -->|SPI| C[Arduino]
    C --> D[Python Acquisition Software]
    E --> G[Event Markers]
    D --> H[Lab Streaming Layer]
    G --> H
    H --> I[Synchronized Recording]
    I --> J[Digital Signal Processing]
    J --> K[Waveform Analysis]
```
*High-level architecture of the ABR research prototype, illustrating embedded acquisition, synchronized stimulus delivery, data transport, and offline signal processing.*

## My Technical Contributions
+ **Embedded acquisition firmware:** Configured the Texas Instruments ADS1299, an eight-channel, 24-bit ADC, and interfaced it with an Arduino Uno using SPI. Investigated low-level hardware access and efficient binary data transmission to improve acquisition throughput.

+ **Signal processing pipeline:** Developed automated epoch extraction, temporal alignment, artifact rejection, digital filtering, and ensemble averaging for recovering low-amplitude signals.

+ **Serial-to-LSL bridge:** Decoded signed 24-bit samples, converted ADC counts to voltage, and published electrophysiological and audio-loopback streams through Lab Streaming Layer (LSL).

+ **Stimulus engine:** Generated alternating-polarity acoustic clicks and associated event markers with audio DAC timestamps.

+ **Session orchestration:** Coordinated acquisition, stimulus generation, recording, and offline analysis through a Python-based workflow.

## Engineering Decisions
**Reduce communication overhead.** Early acquisition tests revealed a substantial difference between configured and effective sampling rates. I investigated lower-level hardware access and compact binary data transmission to improve acquisition efficiency.

**Synchronize at the signal level.** Software event timestamps are vulnerable to latency and clock differences. The acquisition architecture supports an audio-loopback channel sampled on the same ADC clock as the electrophysiological signal, allowing stimulus onset to be estimated from recorded data.

**Recover weak signals through averaging.** The analysis pipeline extracts stimulus-aligned epochs, corrects fractional-sample offsets, rejects high-amplitude artifacts, and averages repeated responses. Opposite stimulus polarities are averaged separately before combination to reduce polarity-dependent interference.

## Results and Limitations

The project demonstrated an end-to-end prototype for synchronized biosignal acquisition, stimulus delivery, and offline signal processing.

Development involved iterative testing of acquisition throughput, timing consistency, and waveform recovery. A key engineering challenge was the difference between the ADC's configured sampling rate and the effective throughput of the host-side acquisition pipeline.

The project was presented at the 2026 UW–Madison Undergraduate Research Symposium. Further validation against established ABR acquisition equipment remained future work.

The system was developed as a research prototype, not a clinically validated diagnostic device.

## Technologies

C/C++, Python, AVR, Arduino, ADS1299, SPI, UART, NumPy, SciPy, Lab Streaming Layer, PortAudio, Matplotlib, XDF.

## Future Engineering Directions

This project motivated my interest in high-performance data acquisition, streaming signal processing, and hardware-software co-design.

Areas I am interested in exploring independently include:

+ Reproducible throughput, packet-loss, and latency benchmarks.

+ Robust binary protocols and precision sample timestamping.

+ Real-time digital filtering and numerical computation in C++.

+ Fixed-point arithmetic and FPGA-based signal processing.

+ Performance comparisons between software and hardware implementations using synthetic signals.

## Research Presentation

Thakkar, K. (2026). Open-Source Tools for Recording Auditory Brainstem Response. University of Wisconsin–Madison Undergraduate Symposium.

[Official Symposium Abstract Book (p. 192)](https://ugradsymposium.wisc.edu/wp-content/uploads/sites/899/2026/08/2026-Undergraduate-Symposium-Abstract-Book-1.pdf#page=194)

## Acknowledgments

This work was conducted through the Undergraduate Research Scholars program at UW–Madison's Speech Processing and Auditory Neuroscience Lab under the mentorship of Dr. G. Nike Gnanateja and Dr. Dhatri S. Devaraju.
