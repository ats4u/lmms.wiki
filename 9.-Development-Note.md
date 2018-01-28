## Adding a field variable which contains current TicksPerTact to Song class

DefaultTicksPerTact is referred by 13 files :

```grep
> grep -r DefaultTicksPerTact *
include/MidiTime.h:const int DefaultTicksPerTact = 192;
include/MidiTime.h:const int DefaultBeatsPerTact = DefaultTicksPerTact / DefaultStepsPerTact;
include/Song.h:const tick_t MaxSongLength = 9999 * DefaultTicksPerTact;
plugins/MidiImport/MidiImport.cpp:		if( !ap || time > lastPos + DefaultTicksPerTact )
plugins/MidiImport/MidiImport.cpp:		if( !p || n.pos() > lastEnd + DefaultTicksPerTact )
plugins/MidiImport/MidiImport.cpp:	double ticksPerBeat = DefaultTicksPerTact / beatsPerTact;
src/tracks/SampleTrack.cpp:	int ticksPerTact = DefaultTicksPerTact * ( nom / den );
src/tracks/SampleTrack.cpp:	float ticksPerTact = DefaultTicksPerTact * nom / den;
src/tracks/Pattern.cpp:	return addNote( Note( MidiTime( -DefaultTicksPerTact ),
src/gui/editors/AutomationEditor.cpp:		int ticksPerBeat = DefaultTicksPerTact /
src/gui/editors/AutomationEditor.cpp:		quantization = DefaultTicksPerTact;
src/gui/editors/AutomationEditor.cpp:	quantization = DefaultTicksPerTact / quantization;
src/gui/editors/PianoRoll.cpp:	m_lenOfNewNotes( MidiTime( 0, DefaultTicksPerTact/4 ) ),
src/gui/editors/PianoRoll.cpp:		int ticksPerBeat = DefaultTicksPerTact /
src/gui/editors/PianoRoll.cpp:			return DefaultTicksPerTact / 16;
src/gui/editors/PianoRoll.cpp:	return DefaultTicksPerTact / text.right( text.length() - 2 ).toInt();
src/gui/editors/PianoRoll.cpp:	return DefaultTicksPerTact / text.right( text.length() - 2 ).toInt();
src/gui/TimeLineWidget.cpp:	m_loopPos[1] = DefaultTicksPerTact;
src/gui/widgets/TimeDisplayWidget.cpp:			tick = ( s->getMilliseconds() * s->getTempo() * (DefaultTicksPerTact / 4 ) ) / 60000 ;
src/core/Engine.cpp:				DefaultTicksPerTact / s_song->getTempo();
src/core/BBTrackContainer.cpp:		( *it )->removeTact( _bb * DefaultTicksPerTact );
src/core/BBTrackContainer.cpp:							DefaultTicksPerTact );
src/core/midi/MidiTime.cpp:	return DefaultTicksPerTact * sig.numerator() / sig.denominator();
src/core/Song.cpp:tick_t MidiTime::s_ticksPerTact = DefaultTicksPerTact;
src/core/Song.cpp:	m_oldTicksPerTact( DefaultTicksPerTact ),
src/core/Song.cpp:		m_ticksPerTact.setValue( DefaultTicksPerTact );
src/core/Song.cpp:			m_ticksPerTact.setValue( OldDefaultTicksPerTact );
```


Let's call the new field variable  **m_currentTicksPerTact**

You should see around here :

[core/Song.cpp]( https://github.com/LMMS/lmms/blob/32f07ac317b42dda42a1d00b0a3b1fa1feef0655/src/core/Song.cpp#L1202 )

```C++
// only save current song as _filename and do nothing else
bool Song::saveProjectFile( const QString & filename )
{
	DataFile::LocaleHelper localeHelper( DataFile::LocaleHelper::ModeSave );

	DataFile dataFile( DataFile::SongProject );

	m_tempoModel.saveSettings( dataFile, dataFile.head(), "bpm" );
	m_timeSigModel.saveSettings( dataFile, dataFile.head(), "timesig" );
	m_masterVolumeModel.saveSettings( dataFile, dataFile.head(), "mastervol" );
	m_masterPitchModel.saveSettings( dataFile, dataFile.head(), "masterpitch" );

	saveState( dataFile, dataFile.content() );

	m_globalAutomationTrack->saveState( dataFile, dataFile.content() );
	Engine::fxMixer()->saveState( dataFile, dataFile.content() );
	if( gui )
	{
		gui->getControllerRackView()->saveState( dataFile, dataFile.content() );
		gui->pianoRoll()->saveState( dataFile, dataFile.content() );
		gui->automationEditor()->m_editor->saveState( dataFile, dataFile.content() );
		gui->getProjectNotes()->SerializingObject::saveState( dataFile, dataFile.content() );
		m_playPos[Mode_PlaySong].m_timeLine->saveState( dataFile, dataFile.content() );
	}

	saveControllerStates( dataFile, dataFile.content() );

	return dataFile.writeFile( filename );
}
```

## Adding field

```C++
Song::Song() :
	TrackContainer(),
	m_globalAutomationTrack( dynamic_cast<AutomationTrack *>(
				Track::create( Track::HiddenAutomationTrack,
								this ) ) ),
	m_tempoModel( DefaultTempo, MinTempo, MaxTempo, this, tr( "Tempo" ) ),
	m_timeSigModel( this ),
	m_oldTicksPerTact( DefaultTicksPerTact ),
	m_masterVolumeModel( 100, 0, 200, this, tr( "Master volume" ) ),
	m_masterPitchModel( 0, -12, 12, this, tr( "Master pitch" ) ),
	m_fileName(),
	m_oldFileName(),
	m_modified( false ),
	m_loadOnLaunch( true ),
	m_recording( false ),
	m_exporting( false ),
	m_exportLoop( false ),
	m_renderBetweenMarkers( false ),
	m_playing( false ),
	m_paused( false ),
	m_loadingProject( false ),
	m_isCancelled( false ),
	m_playMode( Mode_None ),
	m_length( 0 ),
	m_patternToPlay( NULL ),
	m_loopPattern( false ),
	m_elapsedMilliSeconds( 0 ),
	m_elapsedTicks( 0 ),
	m_elapsedTacts( 0 )
{
...
```
**m_currentTicksPerTact** may be similar to **m_tempoModel**





### m_oldTicksPerTact
This variable field seems to tracks MIDI tempo change. This is not quite sure for me.

###  ticksPerTact()
The method ticksPerTact() is merely delegating to MidiTime functions; this seems to be processing MIDI tempo change.

Song.h
```C++
	inline int getTacts() const
	{
		return currentTact();
	}

	inline int ticksPerTact() const
	{
		return MidiTime::ticksPerTact(m_timeSigModel);
	}

	// Returns the beat position inside the bar, 0-based
	inline int getBeat() const
	{
		return getPlayPos().getBeatWithinBar(m_timeSigModel);
	}
	// the remainder after bar and beat are removed
	inline int getBeatTicks() const
	{
		return getPlayPos().getTickWithinBeat(m_timeSigModel);
	}
	inline int getTicks() const
	{
		return currentTick();
	}
```
