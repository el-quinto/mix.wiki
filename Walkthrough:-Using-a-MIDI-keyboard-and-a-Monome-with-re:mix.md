Did you buy a monome with dreams of producing strange piano music after watching [this video](https://vimeo.com/295006) and now have no idea what to do? This is the walkthrough for you.

## Requirements for this walkthrough

 - A Monome
 - A MIDI keyboard
 - Ableton Live Suite 9
 - Max 6 runtime
 - The re:mix device/app

# Initial setup

## Get your Monome connected and working

Make sure you've seen your Monome work - [follow these instructions](http://monome.org/docs/begin) and play with monome_sum. 

## Get your MIDI keyboard working

Make sure your MIDI keyboard can talk to your computer. For some keyboards, this might involve installing a driver from the manufacturer's website. If you're using a MIDI to USB device, you might have to install drivers for that device.

## Installing the Max runtime

Re:mix was developed for Max 6. [Download Max 6 here](https://cycling74.com/downloads/older/). 

Make sure you get the version that's the same bitness as your Ableton Live install; if you're running the 32-bit version of Ableton Live, get the 32-bit installer for Max 6, and if you're running the 64-bit version of Ableton Live, get the 64-bit installer for Max 6. You can find out which version you're running by choosing **Live** &rarr;
 **About Live** (Mac OS X) or **Help** &rarr; **About** (Windows). 

## Configuring Max for Live

Once Max is installed, open Ableton Live. Choose **Live** &rarr; **Preferences** (Mac OS X) or **Options** &rarr;
 **Preferences** (Windows). 

Select the File Folder tab. In the section labeled **Max Application**, press **Browse**. Use your file explorer to navigate to the location to which you installed Max 6. Close the preferences window.

If you succeeded, you'll see a small black splash screen labeled "Max for Live".

# Setting up re:mix

Re:mix can be downloaded from this repository as an archive [by clicking here](https://github.com/el-quinto/mix/archive/master.zip). 

Download the archive and extract the **re[mix]** folder to somewhere easily accessible.

## Adding re:mix to your set

Make sure Ableton Live is running, and start a new set.

From the **re[mix]** folder, double-click on the file called `re[mix].amxd`. Be patient; Live takes a few minutes to load the device. 

Once it finishes loading, you'll see a track called `re:mix` in your Live set. The device will also open a new window, showing a representation of your Monome's grid and some settings. 

![](http://cl.ly/image/2K1b011X2K0z/Image%202015-05-17%20at%208.07.18%20PM.png)

_A fresh Live set with the re:mix device_

In the re:mix device, click the Settings gear. You should see the name of your Monome (`m10000232` in the screenshot below). Press the **night** button; your Monome should glow. If it doesn't, make sure your Monome is correctly connected to your computer.

![](http://cl.ly/image/0M2w1u2y143J/Image%202015-05-17%20at%208.13.34%20PM.png)

_re:mix's setup screen, showing a connected Monome_

## Adding groups

Create 6 new audio tracks in Live. 

From the **re[mix]** folder, drag `group 1.amxd` to the first new audio track, `group 2.amxd` to the second, and so on, until you've dragged each of the Group device files in to their own audio tracks.

Your Live set should look like this now:

![](http://cl.ly/image/1s1X25421800/Image%202015-05-17%20at%208.15.30%20PM.png)

_A Live set with all six re:mix group devices added_

## Testing your setup so far

Before moving on, test that your setup so far works.

Drag a sample from your file explorer in to the re:mix window, on to each of your devices's row:

![](http://f.cl.ly/items/3p0G2j0u2n2K01120F1j/Image%202015-05-18%20at%2012.37.48%20AM.png)

In Live, press the **Play** button. 

On your Monome, press a button from the second, third, etc. rows. The samples you've assigned to each row should trigger in turn.

# Setting up your MIDI keyboard

## Making sure your MIDI setup works

When you press a key on your MIDI keyboard, Live should flash a light in its main window to tell you it received a message. (It won't necessarily make sound.) It's the small yellow square visible in the top-right of [this screenshot](http://cl.ly/image/1b0O103B433h). 

If you're not getting this light when you press keys on your keyboard, try restarting Live while your keyboard is still plugged in, and troubleshooting your MIDI keyboard's connection and drivers.

## Adding the MIDI track

In Live, add a new MIDI track, and drag an instrument on to it. Consider increasing the device's Voices settings to 8 so you can play more notes at once.

Pressing keys on your MIDI keyboard should make noise now, and your Live set should now look like this:

![](http://cl.ly/image/0C053F0s022V/Image%202015-05-17%20at%208.37.04%20PM.png)

_A Live set with re:mix, its groups, and a MIDI track_

# Recording from your MIDI device to re:mix's buffers

## Applying re:mix's input device

From the **re[mix]** folder, drag `input.amxd` to your Live set's MIDI track. Your MIDI track should now look like this:

![](http://cl.ly/image/1j2n0x3N3M2N/Image%202015-05-18%20at%2012.19.34%20AM.png)

_A MIDI track with the re:mix input device applied_

## Starting the recording

In Live, press the **Play** button. Select the re:mix track. 

Set the **pre-roll** value to 16n. 

As soon as you press the **go** button, the re:mix device will start recording your MIDI track to the buffer number shown next to the **go** button. As you do this, you should be able to hear your MIDI instrument, and see re:mix draw the waveform for your MIDI instrument's output. 

If it worked, pressing the row on your Monome that represents the buffer number will trigger the sample you just recorded. (Note that buffer 1 is row 2 on your Monome, buffer 2 is row 3, and so on, to leave room for the buttons on your Monome that re:mix reserves for control keys.)

You can record additional samples in to other buffers by using the **<<** and **>>** keys to increment or decrement the buffer number. 

## Layering buffers

You can assign buffers a different group, from 1 to 6. Buffers on different groups can be played simultaneously; buffers on the same groups will "interrupt" each other. 

![](http://cl.ly/image/1C0400143r3H/Image%202015-05-18%20at%2012.29.28%20AM.png)

_Re:mix showing buffers 2 and 3 having their own groups; these can be started and stopped independently of all of the other buffers._

## Going further

For shortcuts, button modifiers, and other important stuff, check the app's Readme file. It's in your **re[mix]** folder as `readme.txt`, and can also be viewed on this repository [here](https://github.com/el-quinto/mix/tree/master/re%5Bmix%5D) (scroll down). 