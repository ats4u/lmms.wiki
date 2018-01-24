# Improving LMMS's quantization
by [Ats Oka](https://github.com/ats4u/)

## Motivation

The reason why I forked a new branch from LMMS is to improve its quantization functionality.

As I am a contemporary jazz musician, I heavily use various tuplets such as quintuplets, nonuplets etc; such as followings :

* [Vijay Iyer Trio 'Human Nature' | Live Studio Session](https://www.youtube.com/watch?v=NEVJRdo-eHc)
* [Kenny Werner - Dolphin Dance - feat. Johannes Weidenmueller, Ari Hoenig](https://www.youtube.com/watch?v=80EQod7qEmY)

They often switch between various "times" in a song; they often play two or more times at same time,too. There may be no common name for this style but let me call it here as **multiple time switching**. **multiple time switching** is a nondenominational tern of mine but this technique is very popular in various music these days.

Any DAW application which has any quantization functionality other than three or four per a beat could implement multiple time switching. But currently there is no such DAW solution which enables you to input tuplets other than three and four.

I have experimented to implement the quantization in LMMS and I found it was not very difficult.

[![](https://img.youtube.com/vi/z0xKevUfZg8/maxresdefault.jpg)](https://youtu.be/z0xKevUfZg8)


## The Problem is Lack of its MIDI Resolution

The problem is that LMMS's MIDI resolution is 192 which is too low to implement the quantization. 192 is 2 ^ 6 * 3 . It only contains two and three as its factors; therefore it cannot play tuplets other than two and three.

[MidiTime.h](https://github.com/LMMS/lmms/blob/32f07ac317b42dda42a1d00b0a3b1fa1feef0655/include/MidiTime.h)
```C++
// note: 1 "Tact" = 1 Measure
const int DefaultTicksPerTact = 192;
const int DefaultStepsPerTact = 16;
const int DefaultBeatsPerTact = DefaultTicksPerTact / DefaultStepsPerTact;
```

I had to change **DefaultTicksPerTact** to a much larger value like 1920 to implement the quantization; otherwise we would get a rounding error so that the length of a measure becomes shorter for 1/192 measure = 1/48 beat.

By the way 1920 does not contain seven or eleven as its factor but it is not audible anymore.

## The Side Effect of changing **DefaultTicksPerTakt** 

Changing the constant **DefaultTicksPerTakt** drastically affects to LMMS's entire system. But I found it was not very bad thanks for the extremely tidy LMMS's source codes.

Only side effect which I saw is : upper compatibility. Changing **DefaultTicksPerTakt** makes LMMS play older projects faster than expected.

## The Countermeasure for the problem

I have done a cursory research for this and found following pages: 
* [How to make reggae](http://lmms.io/forum/viewtopic.php?f=3&t=3450#p11030)
* [More PPQN? #1530](https://github.com/LMMS/lmms/issues/1530)
* [Disabling or changing the Song Editor's Bar Grid #2171 ](https://github.com/LMMS/lmms/issues/2171)
* [Finer Scaling In The Sequencer #874 ](https://github.com/LMMS/lmms/issues/874)
* [Adjustable grids in the song editor #3395 ](https://github.com/LMMS/lmms/issues/3395)
* [Making Reggae Tutorial 1: “The Basics”](https://archiewahwah.wordpress.com/2013/12/09/making-reggae-tutorial-1-the-basics/)

I found some people do want the quantization. I also found some people want it for Song Editor,too.

For my current assumption is : changing **DefaultTicksPerTakt** from constant value to a variable. Now **DefaultTicksPerTakt** is merely hard coded to 192. If change this to a variable and set its default value to 192, the  affect to LMMS's entire system will be minimized.

