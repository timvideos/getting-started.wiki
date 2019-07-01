These are the things Carl would like fixed.

https://github.com/conda/conda/pull/8846
blocking all? litex builds (maybe all.  all the ones I care about)

https://github.com/timvideos/HDMI2USB-litex-firmware/issues/465
 encoder broken: JPEG file: starts with 0x15 0x0c 
trunk is on fire! :fire: 

Review, maybe untangle, test and apply this MR (when above conda blocker is fixed)
https://github.com/timvideos/HDMI2USB-litex-firmware/pull/475/commits

https://github.com/litex-hub/litex-buildenv-udev/issues/3
 some symlinks are not in the right dirs 
makes debugging hdmi2usb tests cumbersome.

https://github.com/timvideos/HDMI2USB-mode-switch/issues/107
Step towards flashing Opsis less mysterious 

https://github.com/timvideos/HDMI2USB-litex-firmware/issues/474

https://debconf-video-team.pages.debian.net/ansible/usb_install/usb_quick_start.html
Can always use more testing.  This should be rock solid, and everyone reading this page should be intimately familiar with it.

https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=804350#20
Get the vizzini driver into Linux mainline.  It works, tested, just needs the attention of the right person.
Find that person.

https://github.com/timvideos/HDMI2USB-fx2-firmware/issues/13   
"Serial port drops chars" - we have 100's of workarounds, but they all make it harder to debug.  

https://github.com/AlphamaxMedia/netv2-fpga
building the NeTV2 firmware (we just need to do it and report issues if there are any.)

HDMI2USB doen't do HDMI, only DVI
(this needs an issue.)



