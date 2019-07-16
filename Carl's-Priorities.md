These are the things Carl would like fixed.

https://github.com/timvideos/HDMI2USB-litex-firmware/issues/465
 encoder broken: trunk is on fire! :fire: Problem is possibly somewhere in https://github.com/timvideos/litex-buildenv/blob/master/gateware/encoder/core.py or https://github.com/timvideos/litex-buildenv/blob/master/gateware/streamer/core.py

docs for building hdmi2usb:
https://github.com/timvideos/litex-buildenv/wiki/Building-HDMI2USB-Gateware

flashing Opsis is still hard:
https://github.com/timvideos/HDMI2USB-mode-switch/issues/107

for Atlys (for GSoC 2020)
https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=804350#20
Get the vizzini driver into Linux mainline.  It works, tested, just needs the attention of the right person.
Find that person.

https://github.com/timvideos/HDMI2USB-fx2-firmware/issues/13   
"Serial port drops chars" - we have 100's of workarounds, but they all make it harder to debug.  

https://github.com/AlphamaxMedia/netv2-fpga
building the NeTV2 firmware (we just need to do it and report issues if there are any.)

HDMI2USB doen't do HDMI, only DVI
(this needs an issue.)



