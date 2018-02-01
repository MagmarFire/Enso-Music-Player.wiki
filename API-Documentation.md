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

#### void Play(string trackName)

(v1.0) Plays a music track.

trackName: The name of the track to play

#### void Play(MusicTrack track)

(v1.0) Plays a music track.

track: The track to play

#### void Scrub(float time)

(v1.1) Scrubs the currently-playing track to a specific point in its timeline.

time: How far along to scrub the track, in seconds

#### void ScrubAsPercentage(float percentage)

(v1.1) Scrubs the currently-playing track to a specific point in its timeline.

percentage: How far along to scrub the track, as a percentage of the track's length