
Interface:  
NeuroWorks 7.0  
System of naming electrodes - standardized  
Channel labels are differentials between electrodes (Fp1 - F7)  
Selectable  

Montage: a selection of electrodes  
(There are multiple different montages)  
Creating your own montages: mandatory feature  

If you're doing it live  
ADS1299: does it do it (filtering) in silicon or?  

Amplifier has its own build-in filters  
(DC offset filtering)  
All the filtering is post-processing with the possible exception of notch filter  


Sensitivity: post-processing gain parameter  
(makes waveforms huge or small) - uV / mm  
- can change this per channel or globally  
- up and down arrows (ubiquitously) change sensitivity  

Timebase: "paper speed" (30mm per second)  
1 second occupies 3cm of space
- let the user do this manually (with a ruler held up to the screen)
- Can likely default to something reasonable by checking screen resolution in code

EKG thrown in: "basically always"  
Amplitude of the EKG is orders of magnitude different from EEG electrodes  

Overlapping channels (much less frequently used)

Right-click to hide / reset hidden

Even layout  
Layout editor

Montages:
Double banana (based on drawing on scalp)

Colouring is a commonly applied tool  
Low frequency filter: don't use time constants

What are the high and low frequency filters?  
Standardized?  
Every software makes their own decisions about what digital filters to use  
Goals: preserve the spectral truth, favour preserving the time domain  
Filters other than the Bessel filter affect the time domain  
- Maybe let the user select their filter (but bury that in the settings)  

Display montage map
- Sanity check

Display control
- Very configurable

Time scale markers:  
1 second and 200ms  
Important: change saturation of these  
(global settings)  

left and right arrows: convention is that the whole screen advances by 1  
Also, mouse scroll wheel  

No zoom needed, so:  
Click and drag screen to move (more important)  
Highlight horizontally not useful; select multiple   

Current time indicator: super useful (toggle it on and off)

Different functionality: (one one line), place markers, and it will tell you:
- time between
- average frequency between
- peak to peak amplitude

Ruler display: draggable, lets the user measure things

Vertical: Hz
Auto peak detection?

Frequency domain analysis:  
1 - toggle  
Shows a spectrogram: 0-20Hz and 0-3.5 uV (or decibels); microvolts are more relevant  
(microvolts of power in each frequency component)  
Can select   
DSA (density spectral array)   
- fully configurable, can select which electrodes contribute  
electrode - avg of all  

What math is used: modifiable at higher levels (just pick one for proof of principle)  
Use a 'regular old FFT' (with hanning / hamming window)  
Nowadays: mult-taper (slepping window?) 4-6 orthogonal tapering functions (independent estimates)  
+ take an average  
(less variance, 95% confidence interval, cool statistics)  
It's nice to be able to have the option to do more advanced math *and* easy/simple math  

Other nice things:  
Screenshot functional  

Exportable settings profiles?  
- where buttons on the screen are  

When they set it up, 

Horizontal lines: aliasing / saturation of the amplifier  
- in the data (not in the post-processing / view)
- helps identify artifacts

In kids - there are certain biological things that are very high

Showing 'selected channels' - bolded text?

Important to see things 'as though they were printed'  
Preference to see everything at once (but all the settings allowing the user )

Frequently, space bar will toggle 'live playback': one page per second or 2 seconds (start and stop with the space bar)
- nullified by any interaction
- configurable live - not bad
- Why one page at a time: historical reasons (
  - easier if smooth? Maybe not: might be moving too fast
- most have the ability to scroll along in real time (spending as long reading it as it took to record)

Live recording: will still advance by page (not by second / ...)

Questions:

- what does it look like live?
- File is recorded 'in the format in which it was recorded by the tech'
- Could decide to always recorded with defaults, and data itself is recorded the same way each time
- Records 
Tech is anticipating what the doctor would do
e.g.

Vertical marker that says 'montage changed'

Impedance mismatch? Activate 60Hz notch (only true for the notch)  
ADS499 - actual analog notch filter baked in for 50 or 60 Hz  
  - Make this clear in the UI
Truth be told - smartest thing is to do all the filtering digitally  
Typically there's a lowpass hardware filter for anti-aliasing  

Spectrograph: frequently the whole study  
When you click into it, it brings up that area  
(each x corresponds to a 3 or 10-second window averaged)  
How many bands does it sort things into? (Frequency resolution)  
  - you'll often see that - computationally easier
  - for clinical reasons, they want as much (minimum 0.5 Hz over 20 Hz)

Default: 5dB = red, blue = -40dB

Can separately configure what the Power Spectral Density image represents  
(e.g. 10 minutes, 30 minutes, whole study etc)  
Bins: 4 or 5 - delta, alpha, beta, theta, gamma  

Medical device design:  
Doctors are at once:  
- young, intelligent, etc.
- Love conventions

Toggle into a 'dummy mode'  
(dummy spectrogram)

Concrete example: Montreal Neurological Institute  
Anaesthesiologists - want a device that will do what they need, but are only 6 voices among 50

Regulations etc

'Wouldn't it be nice' -  
'User profiles' (access levels)?   
Long range radio for settings?   
  line of sight is ideal, but you don't need it   
  lots of lora enabled applications in a hospital   
  regulatory-wise: would we be able to use this (concerns about interference?)  
  lora transponders in devices to track the location  

These devices are usually not on the network  
(usually wired to each other with serial)  
They're often bluetooth-enabled, but the techs only use it to change the settings  
Not used with wifi: policy  

Next steps:
- figure out architecture
- figure out MVP that respects that architecture (don't throw away work)

This is where companies disagree  
when montage is switched  
It's nice to keep: notch filter, low and high frequency settings, gain  

Tech: changes the settings 
- don't lump them because frequency filters usually don't have to change
- you will always re-montage and change the gain

Event markers: crucial
- manually placed during and after the recording
- EDF+ support (for annotations)

Time internally referenced  
Having a 'gregorian time' is important (because clinical events are recorded that way)  