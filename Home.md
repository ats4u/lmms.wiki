# Improving LMMS's quantization
by [Ats Oka](https://github.com/ats4u/)

## About Me

At the beginning of all, please let me introduce myself. I am very new to open source community and this is actually my first contribution. So is writing in English because I am from Japan. SO please excuse me if there is anything which lacks politeness or contains vulgarity. It is because of my lack of experience.

And this is also the first attempt to write in C++ and publish it to the public. Because my entire career as a programmer has been made by writing Delphi and Java... So my modification may consist bad manner of writing in C++.

Excuse me in advance.

I am also a jazz guitarist.
* [1 YouTube](https://www.youtube.com/watch?v=8-z6FS6s76s)
* [2 SoundCloud](https://soundcloud.com/ats4u/dolphin-dance-absmile-20171216-short)

Thus, computer music things are also very new to me, too.

## Motivation

### Multiple Time Switching

The reason why I forked a new branch from LMMS is to improve its quantization functionality.

As I am a contemporary jazz musician, I heavily use various tuplets such as quintuplets, nonuplets etc; such as these :

* [Vijay Iyer Trio 'Human Nature' | Live Studio Session](https://www.youtube.com/watch?v=NEVJRdo-eHc)
* [Kenny Werner - Dolphin Dance - feat. Johannes Weidenmueller, Ari Hoenig](https://www.youtube.com/watch?v=80EQod7qEmY)

In the video, Vijay Iyer plays the song in 13 time. In the first part of this song, he divide 13 as 5, 5, 3 then change the way to divide as 3, 3, 3, 4; that is, the song is played 13 time. Kenny Werner plays the intro in 5 time and latter in 7, then change to the 4 time swing.

They often switch between various "times" in a song; they often play two or more times at same time.There may be no common name for this style but let me call it here as **multiple time switching (MTS)** .  Multiple time switching is a nondenominational tern of mine but this technique is very popular in various music these days.

Basically any DAW application which has any quantization functionality which enables you to input tuplets other than three or four per a beat could implement multiple time switching; currently there are some of such DAW solutions,but they are not specialized for the purpose.

### Bar Length Modification

In the following video, its time signature changes temporary.

* [Mastodon - Cut you up with a Linoleum Knife](https://www.youtube.com/watch?v=53s13hXBX8w)

Listening to this at first time, you might think this is all in four time, but it is not. The last bar in its intro part of this song is actually three time. Let me call it here as **bar length modification (BLM)**.  This might be commonly called as Time Signature Change.

## The Current Situation
In many DAW solution, **multiple time switching** may be performed by shrinking five quarter notes in to the size. This method is available without any special appliance, but it is not effective.

**bar length modification** is supported in many DAW applications. LMMS does not currently support bar length modification. In LMMS, time signature is defined and scoped at entire project and cannot be limited to specific part of the song.


## The Result of My Experiment to implement MTS and BLM 

I have experimented to implement the quantization in LMMS and I found it was not very difficult.

[![](https://img.youtube.com/vi/z0xKevUfZg8/maxresdefault.jpg)](https://youtu.be/z0xKevUfZg8)

In this video, modified version of LMMS is shown. This modified version of LMMS is enabled to input 1/7 and 1/5. And the bar consists multiple time signature of 7 time, 5 time and 3 time at same time.

While I am playing around the experimental version, I have found some problems.

## Problems
When I experimentally implement the extended quantization, I have encountered some problems. 

## Increasing DefaultTicksPerTact

The entire problem is caused by insufficient LMMS's MIDI Resolution.

The problem which would be suffered when we implement extended quantization is LMMS's MIDI resolution. Currently, LMMS's MIDI resolution is 192 which is too low to implement the quantization. 192 is 2 ^ 6 * 3 . It only contains two and three as its factors; therefore it cannot play tuplets other than two and three.

[MidiTime.h](https://github.com/LMMS/lmms/blob/32f07ac317b42dda42a1d00b0a3b1fa1feef0655/include/MidiTime.h)
```C++
// note: 1 "Tact" = 1 Measure
const int DefaultTicksPerTact = 192;
const int DefaultStepsPerTact = 16;
const int DefaultBeatsPerTact = DefaultTicksPerTact / DefaultStepsPerTact;
```

When I experimentally implement extended quantization in LMMS, I had to change **DefaultTicksPerTact** to a much larger value like 1920 to implement the quantization; otherwise we would get a rounding error which causes note length which spans one bar will be shorter for a tick than the correct length of the bar. The length of a measure becomes shorter for 1/192 measure = 1/48 beat.

> By the way 1920 does not contain seven or eleven as its factor but it is not audible anymore.

## The Side Effect of increasing **DefaultTicksPerTact** 

Changing the constant **DefaultTicksPerTact** drastically affects to LMMS's entire system. But I found it was not very bad thanks for the highly organized tidy LMMS's source codes.

Only side effect which I saw is backward compatibility; changing **DefaultTicksPerTact** makes LMMS play older projects faster than expected.

## Previous Discussions Related to Increasing LMMS's PPQN

I have searched the net about this and found following pages:

* [How to make reggae](http://lmms.io/forum/viewtopic.php?f=3&t=3450#p11030)
* [More PPQN? #1530](https://github.com/LMMS/lmms/issues/1530)
* [Disabling or changing the Song Editor's Bar Grid #2171 ](https://github.com/LMMS/lmms/issues/2171)
* [Finer Scaling In The Sequencer #874 ](https://github.com/LMMS/lmms/issues/874)
* [Adjustable grids in the song editor #3395 ](https://github.com/LMMS/lmms/issues/3395)
* [Making Reggae Tutorial 1: “The Basics”](https://archiewahwah.wordpress.com/2013/12/09/making-reggae-tutorial-1-the-basics/)

* [How To Use Triplets In Beat Editor?](https://lmms.io/forum/viewtopic.php?t=5892)
* [Is there a way to do quintuplets or septuplets in LMMS?](https://lmms.io/forum/viewtopic.php?f=7&t=25945)
* [Disabling or changing the Song Editor's Bar Grid](https://github.com/LMMS/lmms/issues/2171)
* [Editing bass track in Piano Roll - won't show green lines](https://lmms.io/forum/viewtopic.php?t=4869)

* [Disabling or changing the Song Editor's Bar Grid #2171](https://github.com/LMMS/lmms/issues/2171)

I found some people do want the quantization. I also found some people want it for Song Editor,too.

## Possible Countermeasures for the Side Effect

As a countermeasure to this side effect, two thoughts came into my mind :

1. Dynamic DefaultTicksPerTact Method ( DDM )
2. Static DefaultTicksPerTact Method ( SDM )

### 1. Dynamic DefaultTicksPerTact Method (DDM)
For the current state, **DefaultTicksPerTact** is merely hard coded to 192. Changing **DefaultTicksPerTact** from constant value to a field variable on the Song object allows entire system to dynamically change PPQN.

### 2. Static DefaultTicksPerTact Method (SDM)
Let **DefaultTicksPerTact** remain a constant value and increase it to any sufficient value. Whenever the system loads a project file, adjust values for position and length of every single notes. If the new value of DefaultTicksPerTact is 3840, this is 20 times larger than the original value 192. Adjusting values for position and length of the notes by multiplying them by 20 makes LMMS to play older project files correctly.


## Discussion
* Both methods may need some modification of project file because they need to store current PPQN value to the project file. Possible countermeasure of the breaking backward compatibility is setting good default value for it. Its backward compatibility will not be broken if the song loader regards absence of PPQN in those project files as 48 (=192 TicksPerTact).
* DDM requires that every objects which refers DefaultTicksPerTact must keep the pointer to the current Song object which they often do not keep.
* SDM requires conversioning of old project files because old project files will be played too fast if PPQN is increased. The new routine to traverse every notes inside every track objects.

There are 13 files which refer DefaultTicksPerTact :
* include/MidiTime.h 
* include/Song.h 
* plugins/MidiImport/MidiImport.cpp 
* src/tracks/SampleTrack.cpp 
* src/tracks/Pattern.cpp 
* src/gui/editors/AutomationEditor.cpp 
* src/gui/editors/PianoRoll.cpp 
* src/gui/TimeLineWidget.cpp 
* src/gui/widgets/TimeDisplayWidget.cpp 
* src/core/Engine.cpp 
* src/core/BBTrackContainer.cpp 
* src/core/midi/MidiTime.cpp 
* src/core/Song.cpp

## Decision

At the time of encountering to the problem, SDM seemed proper for me. It seemed to me that many parts of LMMS does not have the reference to the current Song object. If PPQN is dynamic the current PPQN value should be in the current Song object. Miditime.cpp actually have some values that reflects the state of the current Song object without having the reference to the Song object. Modifying all the modules which are dependent of the Song object to have the reference to the Song object may be possible, but it seems to me that Static DefaultTicksPerTact method is simpler.



## The Modified Version of PianoRoll

The following screenshot is of the modified version of PianoRoll.

[[https://github.com/ats4u/ats4u.github.io/blob/master/lmms-new-pianoroll.png]]

