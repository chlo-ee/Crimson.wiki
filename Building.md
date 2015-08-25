# Building Crimson
## Prerequisites
### Hardware
Crimson relies on AOSP which needs about **10GB of RAM** or swap. If you're getting strange abort-messages try increasing the swapspace!
### Software
Crimson buid-scripts rely on a **Linux**-environment. Most distributions come with a pretty good collection of build-tools. You should install them if you haven't already.

Furthermore you will need **Python** (2.7 works perfectly well). Python3 will probably not work - which is why the build-scripts try setting up a virtual environment using Python2.7. I highly recommend using this! To use this feature you will however need **virtualenv2** installed.

Last but not least for some Android.mk-files you will need **Gradle** installed. I personally prefer the use of a Gradle installation to the Gradle-wrapper because I made the experience that an installation will work more reliably.
### Personal health
Well... You will probably spend much time trying to get this to work since every setup is different. I have tried very hard to give you the easiest possible scripts and mods - however you will go crazy at first. Especially because compiling AOSP takes an awful amount of time and the mean errors will occur in the end. So be warned
## The actual work
### Getting your tree
First you have to look at the available branches. Currently there are only "master" and "Hammerhead". Master holds only a skeleton so you won't be able to directly build from it. If you own a hammerhead device you're lucky. The hammerhead-branch should be your way to go. If not you can always create a new branch for your device.
### Building
Building should be as simple as configuring the first few lines in build.sh and running it.
### Installing
Flashing your device works as always. Just be warned that the images you created could **destroy** your device. **I am not responsible for damage of any kind!**

Anyway... For your images have a look at out/target/product/hammerhead/*.img