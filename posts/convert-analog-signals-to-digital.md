---
title: "Convert Analog Signals to Digital Signals Steps"
date: 2007-11-15
original_url: https://ccie11440.blogspot.com/2007/11/convert-analog-signals-to-digital.html
source: https://ccie11440.blogspot.com/
---

**Step 1 Sampling:**  
The analog signal is sampled periodically. The output of the sampling is a pulse amplitude modulation (PAM) signal.  
  
**Step 2 Quantization:**  
The PAM signal is matched to a segmented scale. This scale measures the amplitude (height) of the PAM signal.  
  
**Step 3 Encoding:**  
The matched scale value is represented in binary format.  
  
**Step 4 Compression:**  
Optionally, voice samples can be compressed to reduce bandwidth requirements. Analog-to-digital conversion is done by digital signal processors (DSPs), which are located on the voice interface cards. The conversion is needed for calls received on analog lines, which are then sent out to a packet network or to a digital voice interface.

CCIE#11440 (R&S, SP)
CCSI#31346
