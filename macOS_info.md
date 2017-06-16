# macOS Setup Information

This page will explain how to configure macOS for the RTL-SDR dongle and Pyaudio for real-time DSP using internal and external audio devices. 

## RTL-SDR

The device you are configuring is the TV tuner USB dongle known as the [RTL-SDR](http://www.nooelec.com/store/sdr/sdr-receivers/nesdr-mini-rtl2832-r820t.html), which as this link shows can be purchased for under $20. During the tutorial a number of these dongles will be available hands-on experiment with signal capture and processing the signals into playback information, e.g., music, speech, and data bits. Not required, but encouraged for the hardware tinkerer, is to purchase your own dongle. 

On to the software driver set-up. There are several options available for macOS. A nice overview to consider is found at [UC Berkeley](https://inst.eecs.berkeley.edu/~ee123/fa12/rtl_sdr.html). From this link you will find macOS set-up details, but will likely not work without additional work. See for example (http://www.rtl-sdr.com/installing-gqrx-on-osx-el-capitan/).

### Getting It Done with Relative Ease

I suggest taking the *Homebrew* route. If you are new to Homebrew see   

### Setting Up a GUI Receiver App (optional)

After setting up the drivers, you optionally can install an SDR receiver application known as [GQRX](http://www.rtl-sdr.com/installing-gqrx-on-osx-el-capitan/). Screen-shot of the application on macOS is shown below.

![Gqrx_screenshot](images/Gqrx_screenshot.png)