LMMS's time signature is implemented by extended zoom factor. In my opinion, this decision limits LMMS's scalability.

> Song.h
```c++
inline int ticksPerTact() const
{
	return MidiTime::ticksPerTact(m_timeSigModel);
}
```
PPT is an important idea to draw user created music as a visible picture. It is acronym of Pixel Per Tact(Measure).

Unfortunately many parts of drawing algorithm in LMMS generate PPT by Ticks Per Tact value which is dependent on time signature.This results that changing time signature is visible as scale change of drawn objects.


