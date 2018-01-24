# Improving LMMS's quantization
by [Ats Oka](https://github.com/ats4u/)

## Motivation

The reason why I forked a new branch from LMMS is to improve its quantization functionality.

As I am a contemporary jazz musician, I heavily use various tuplets such as quintuplets, nonuplets etc; such as followings :

* [Vijay Iyer Trio 'Human Nature' | Live Studio Session](https://www.youtube.com/watch?v=NEVJRdo-eHc)
* [Kenny Werner - Dolphin Dance - feat. Johannes Weidenmueller, Ari Hoenig](https://www.youtube.com/watch?v=80EQod7qEmY)

They often switch between various "times" in a song; they often play two or more times at same time,too. There may be no common name for this style but let me call it here as **multiple time switching**.

Any DAW application which has any quantization functionality other than three or four per a beat could implement multiple time switching. But currently there is no such DAW solution which enables you to input tuplets other than three and four.

I have experimented to implement the quantization in LMMS and I found it was not very difficult. The problem is that LMMS's MIDI resolution is 192 which is too low to implement the quantization.

192 is 2 ^ 6 * 3 . It only contains two and three as its factors; therefore it cannot play tuplets other than two and three.

[MidiTime.h](https://github.com/LMMS/lmms/blob/32f07ac317b42dda42a1d00b0a3b1fa1feef0655/include/MidiTime.h)
```C++
// note: 1 "Tact" = 1 Measure
const int DefaultTicksPerTact = 192;
const int DefaultStepsPerTact = 16;
const int DefaultBeatsPerTact = DefaultTicksPerTact / DefaultStepsPerTact;
```



I have done a cursory research for this and found following pages: 
* [How to make reggae](http://lmms.io/forum/viewtopic.php?f=3&t=3450#p11030)
* [More PPQN? #1530](https://github.com/LMMS/lmms/issues/1530)
* [Disabling or changing the Song Editor's Bar Grid #2171 ](https://github.com/LMMS/lmms/issues/2171)
* [Finer Scaling In The Sequencer #874 ](https://github.com/LMMS/lmms/issues/874)
* [Adjustable grids in the song editor #3395 ](https://github.com/LMMS/lmms/issues/3395)
* [Making Reggae Tutorial 1: “The Basics”](https://archiewahwah.wordpress.com/2013/12/09/making-reggae-tutorial-1-the-basics/)

