***
# This page is still under construction.
***

# API Documentation

The following is a list of all available functions and settings Ensō supports.

## MusicPlayer

### Settings

#### float CrossFadeTime

(v1.0) The time, in seconds, for a track to completely crossfade to another track.

#### float CurrentLength [readonly]

(v1.1) The length of the current track, in seconds.

#### float CurrentTime [readonly]

(v1.1) The play position of the current track, in seconds.

#### List\<MusicTrack\> Tracks

(v1.0) The list of loaded music tracks.

#### MusicTrack PlayingTrack [readonly]

(v1.0) The track that is currently playing.

#### float Volume

(v1.0) The player's volume. Accepts values from 0 to 1.

### Functions

#### void FadeInAtPoint(string name, float time)

(v1.1) Fades in the track with the given name starting at the given point on its timeline.

name: The name of the track to play. Note that this name is the unique name that the developer assigns each track, not the name of the asset itself.
time: The time to fade the track in at, in seconds

#### void FadeInAtPoint(MusicTrack track, float time)

(v1.1) Fades in the track with the given name starting at the given point on its timeline.

name: The track to play
time: The time to fade the track in at, in seconds

#### void Play(string trackName)

(v1.0) Plays a music track.

trackName: The name of the track to play. Note that this name is the unique name that the developer assigns each track, not the name of the asset itself.

#### void Play(MusicTrack track)

(v1.0) Plays a music track.

track: The track to play

#### void PlayAtPoint(MusicTrack track, float time)

(v1.1) Plays the track starting at the given point on its timeline.

track: The track to play
time: The time to play the track at, in seconds

#### void Scrub(float time)

(v1.1) Scrubs the currently-playing track to a specific point in its timeline.

time: How far along to scrub the track, in seconds

#### void ScrubAsPercentage(float percentage)

(v1.1) Scrubs the currently-playing track to a specific point in its timeline.

percentage: How far along to scrub the track, as a percentage of the track's length