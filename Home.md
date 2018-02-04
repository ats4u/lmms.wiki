# Improving LMMS's quantization
by [Ats Oka](https://github.com/ats4u/)

## Motivation

The reason why I forked a new branch from LMMS is to improve its quantization functionality.

As I am a contemporary jazz musician, I heavily use various tuplets such as quintuplets, nonuplets etc; such as these :

* [Vijay Iyer Trio 'Human Nature' | Live Studio Session](https://www.youtube.com/watch?v=NEVJRdo-eHc)
* [Kenny Werner - Dolphin Dance - feat. Johannes Weidenmueller, Ari Hoenig](https://www.youtube.com/watch?v=80EQod7qEmY)

They often switch between various "times" in a song; they often play two or more times at same time. There may be no common name for this style but let me call it here as **multiple time switching (MTS)** .  Multiple time switching is a nondenominational tern of mine but this technique is very popular in various music these days.

Any DAW application which has any quantization functionality other than three or four per a beat could implement multiple time switching. But currently there is no such DAW solution which enables you to input tuplets other than three and four.

In this song, the bars change its length.

* [Mastodon - Cut you up with a Linoleum Knife](https://www.youtube.com/watch?v=53s13hXBX8w)

Listening to this at first time, you might think this is all in four time, but it is not. The last bar in the intro part of this song is actually three time. Let me call it here as **bar length modification (BLM)**. 

## The Current Situation
In many DAW solution, **multiple time switching** may be performed by shrinking five quarter notes in to the size. This method is available without any special appliance, but it is not effective.

**bar length modification** is supported in many DAW applications. LMMS does not currently support bar length modification.


## The Result of My Experiment to implement MTS and BLM 

I have experimented to implement the quantization in LMMS and I found it was not very difficult.

[![](https://img.youtube.com/vi/z0xKevUfZg8/maxresdefault.jpg)](https://youtu.be/z0xKevUfZg8)

But I have found some problems.

## Problems
When I experimentally implement the extended quantization, I have encountered some problems. I will describe those problems in the other pages.


### [How to increase DefaultTicksPerTact ]( https://github.com/ats4u/lmms/wiki/1.-Increasing-DefaultTicksPerTact )

