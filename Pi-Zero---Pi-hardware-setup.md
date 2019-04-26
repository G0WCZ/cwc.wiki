This ought to be more configurable, but for now:

BCM17 - connector pin 11 - morse out
BCM27 - connector pin 13 - morse in - use 10k pullup resistor to 3V3
BCM13 - conncetor pin 33 - PWM audio morse out.  

See https://cdn-learn.adafruit.com/downloads/pdf/adding-basic-audio-ouput-to-raspberry-pi-zero.pdf for details of audio output circuit. Basically voltage divider and low-pass filter to make a headphone output.

Circuit diagram and HAT layout to come