(the original file for this page is on this [google doc](https://docs.google.com/document/d/1TbABqi4KHAE674gUkDSgM7bA1ZVFMc1fjFgu1kjtkyY/edit?usp=sharing))

# Overview
The Duovero on the Aerocore uses the Yocto system. The gumstix packages for the Yocto project can be found in https://packages.gumstix.com/

The list of yocto releases are
* 1.8 fido
* 1.7 dizzy
* 1.6 daisy
* 1.5 dora
* 1.4 dylan

you can check the yocto version that built your image after you boot your Duovero using the console. Another way of checking is by looking at the yocto channels used:

```
$ smart channel --show
```

You might have to add the repositories for a specific version. To do this execute the command
```
$ smart channel --add https://packages.gumstix.com/<yocto-release> 
```

I recommend currently using the "daisy" because it contains gcc 4.8.1
`$ smart channel --add https://packages.gumstix.com/daisy`

If you have an old image of the yocto (say like 1.4 dylan) then you can upgrade by executing
`$ smart channel upgrade`

This will take a long time, so you may want to consider creating a new SD card instead?

Remove the graphics environment (xfce4)
```
smart search --installed
smart remove xfce
smart remove xfdesktop
```

# 1. Build the duovero console image

To build an SD card image use Ubuntu (you can install one in a [VirtualBox](https://www.virtualbox.org/wiki/Downloads)) and follow the instructions in https://github.com/gumstix/yocto-manifest

resources
* http://www.jumpnowtek.com/yocto/Duovero-Systems-with-Yocto.html

After you have created the sd card boot it and let's work on setting it up.

Poky uses smart as the package manager (software installer)

Here are some example commands
```
$ smart update
$ smart channel --show
$ smart channel --add https://packages.gumstix.com/daisy
$ smart install packagegroup-core-sdk #for gcc/g++
$ smart channel --disable url0-duovero
$ smart channel --remove url0-duovero
```




