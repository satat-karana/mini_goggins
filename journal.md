---
title: "Mini Goggins: BLARE Alarm Clock"
author: "2ofClubs"
description: "Because the perfect way to start your day is with some good ol' screaming... right?"
created at: "12/2/2026"
---

# Welcome! :)

* (dates are in mm/dd/yyyy)
* The guide I used was: https://fabricate.hackclub.com/docs/blare/getting-started

## 12/2/2026
Tony Stark Larping Time :)

Have i been dreaming about doing stuff like this since i was seven? yeah. But did I do anything about it? <br>
Nope. <br>
And so my story as a beginner starts here, at the intersection between the coolest looking guided project the fabricate page had to offer, and a terrible sleep schedule.

Before I started with my more ambitious projects, i settled on an alarm clock, that played between a few selected tracks of David Goggins speeches, the famous Erwin Smith speech (brings a tear to my eye every time🥹), few fun songs to start of the weekends, and one specific feature meant to carry me and my pecs to new heights.
<br> 

That being a "nosepad" as a tracker for the pushups i'd be required to turn off the screaming, and everyday, the required amount would increase by one. As the first step, I began with the first step recommended in the guide: planning my clock.

Quick mention though. The repository won't include any of the audio files I'll personally use because they'll most certainly have some sort of copyright. But instead, I'll figure out a way to upload the files to the alarm clock. How?
I don't know, but we'll cross that bridge when we get there.
Here's my two current designs, I think I like the second a bit more.
<img width="500"  alt="First Design of the Mini Goggins" src="https://github.com/user-attachments/assets/ae795446-8485-4818-a48e-4b47087ffc13" />
<img width="500" alt="Second Design of the Mini Goggins" src="https://github.com/user-attachments/assets/13581963-5d0d-4a5a-80c8-553c7e2e4c4a" />
<br>
* The first one is a bit reminiscent of an old four function calculator.
* The second one is kinda modeled to look like an old digital clock mixed with a chess timer.
* Both designs still maintain the same functions:
  - 3 buttons
  - A larger nose pad button, which also serves as an alt key for the three primary buttons
  - A display
  - Hole(s) ? for the speaker
<br>
A bit more about the features of the buttons:

* Of the three primary buttons -
  - the first will correlate/correspond to the alarm setting/function, at which the display will change to show at what time the alarm is set to, then:
     - the first button will increase the hour (after looping back around, the day of the week will move up)
     - the second button will increase the minutes in intervals of 10
     - the third button will disable the alarm
     - the fourth alt button will back to the regular/home display (and serve as the pushup counter when the alarm begins)
   - the second button will correspond to the time displayed on the clock, at which point the time will begin to blink
     - the buttons will function exactly the same as before.
   - the third button will choose which order the audio files play in
     - the first button moves up the screen
     - the second button moves down the screen
     - the third button locks on/selects whatever the user is hovering over, allowing for the use of the first and second buttons to move the file up and down the order. Clicking the third button again will deselect the file.
     - the fourth button will got back to the home display.

Of how the code may function and include (just throwing thoughts of the very, very little programming knowledge I have ... for now 😎 ):
* Day of the week variable
* Hour variable
* Minute variable
* An array or matrix for the ordering of the audio files
* Alarm variable

* Using the basics of counting the minute after the user sets the time, the clock will begin to work. The clock checks in 5 minute intervals (or maybe every loop? - whichever's most battery and speed efficient) to see if the time variables
  (maybe the hour and minute variables will be together in a matrix?) matches with the set alarm, which at that point it looks at the order of files, and calls the one with index 0/whichever's first.

* Clicking the second button to change the time will reset/pause (I'm still not sure -- I have to more research on efficacy/efficiency when it comes to dealing with hardware) whichever function is responsible for keeping time
   - as of now, the only way I know how is by triggering a like the stopwatch function -- I'm sure it's not called that, but I know that there was a c++ function I used years back that did it, so naturally the superior language would have it?
 
> While I am well aware of the many, many issues and oversights present with the current plan presented, I'm still a firm believer in create and design first, worry later. I find that worrying about sizing and the logistics eliminates out-of-the-box ideas, as creativity is forced down to a scope of only known possibilities, and already trekked lands.

**` Time spent: 1hr, 30 minutes `**

Parts I think I'll need on top of the kit (not finalized):

| Part | Use |
|---|---|
| Speaker | To play real audio, rather than just buzzing |
|mini SD card | To store the audio files |
Large 1:1 button| For the nose pad button |
