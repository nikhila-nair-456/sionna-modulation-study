
# Sionna Modulation Study

Simulated QPSK, 16-QAM and 64-QAM over a noisy (AWGN) channel
using NVIDIA Sionna. QPSK made the fewest errors and 64-QAM the
most, showing the trade-off between data rate and reliability.
Built on NVIDIA's "Hello, world!" tutorial.

## Results

![Error graph](error_graph.jpeg)
Bit error rates from 0 to 12 dB

![QPSK](qpsk.jpeg)
QPSK: 2 bits per symbol

![16-QAM](16qam.jpeg)
16-QAM: 4 bits per symbol

![64-QAM](64qam.jpeg)
64-QAM: 6 bits per symbol

![5 dB](ebno_5db.jpeg)
Received symbols at 5 dB: more spread out

![20 dB](ebno_20db.jpeg)
Received symbols at 20 dB: tighter clusters
