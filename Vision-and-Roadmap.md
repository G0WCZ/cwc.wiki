# The CW Commuter (CWC)

## Vision
A full implementation of the bitoip protocol (along with some protocol development to end up with:
* an active community of CWC users globally
* a range of devices and ways in to using CWC -- low cost, build-your-own, use-your-computer, use your phone
* CWC is radio-like in that it doesn't always work reliably, that it feels analog
* that CWC expresses the "radioness" and "unreliabiity" of the underlying internet -- because us hams know how to do resends and error correction in our heads
* CWC is very bandwidth-efficient
* CWC eschews features in favour of CW and CWC-specific operating practices

And later:
* CWC extends to real radio connections (via CW regeneration and keying interface)
* CWC is useful for CW training

## Roadmap

This is a quick roadmap of where this is going.  

1. Basic CWC/bitoip implementations with minimum complexity, so going as far as:
* ability to send/receive morse and is usable/not horrible. quirks are okay but not too many.
* works on a local network
* works on a single-channel reflector

This is the MVP feature set. Includes hardware support on Pi or arduino and via serial port.

2. Channels
* reflectors get channels
* stations get channel selection
* time sync implementation


