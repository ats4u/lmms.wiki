## The Problem is Lack of its MIDI Resolution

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

Changing the constant **DefaultTicksPerTact** drastically affects to LMMS's entire system. But I found it was not very bad thanks for the highly tidy LMMS's source codes.

Only side effect which I saw is backward compatibility; changing **DefaultTicksPerTact** makes LMMS play older projects faster than expected.

## Previous Discussions Related to Increasing LMMS's PPQN

I have done a cursory research for this and found following pages:
* [How to make reggae](http://lmms.io/forum/viewtopic.php?f=3&t=3450#p11030)
* [More PPQN? #1530](https://github.com/LMMS/lmms/issues/1530)
* [Disabling or changing the Song Editor's Bar Grid #2171 ](https://github.com/LMMS/lmms/issues/2171)
* [Finer Scaling In The Sequencer #874 ](https://github.com/LMMS/lmms/issues/874)
* [Adjustable grids in the song editor #3395 ](https://github.com/LMMS/lmms/issues/3395)
* [Making Reggae Tutorial 1: “The Basics”](https://archiewahwah.wordpress.com/2013/12/09/making-reggae-tutorial-1-the-basics/)

I found some people do want the quantization. I also found some people want it for Song Editor,too.

## My ideas about Countermeasure for the Side Effect

As a countermeasure to this side effect, two thoughts came into my mind :

1. Dynamic DefaultTicksPerTact Method ( DDM )
2. Static DefaultTicksPerTact Method ( SDM )

### 1. Dynamic DefaultTicksPerTact Method (DDM)
For the current state, **DefaultTicksPerTact** is merely hard coded to 192. Changing **DefaultTicksPerTact** from constant value to a field variable on the Song object allows entire system to dynamically change PPQN.

### 2. Static DefaultTicksPerTact Method (SDM)
Let **DefaultTicksPerTact** remain a constant value and increase it to any sufficient value. Whenever the system loads a project file, adjust values for position and length of every single notes. If the new value of DefaultTicksPerTact is 3840, this is 20 times larger than the original value 192. Adjusting values for position and length of the notes by multiplying them by 20 makes LMMS to play older project files correctly.


## Discussion
* Both methods need to keep current PPQN value to the project file.
* Its backward compatibility will not be broken if the song loader regards absence of PPQN in those project files as 48 (=192 TicksPerTact).
* DDM requires that every objects which referes DefaultTicksPerTact must keep the pointer to the current Song object.
* SDM requires a new routine to traverse every notes inside every track objects.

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
