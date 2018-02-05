## Why am I getting an error saying, "An exception occurred when creating and caching the <name> music clip: length," or some variation thereof?

This is caused by the specified loop points being out of the track's physical range. For instance, if the track is 1000 samples long and has a LOOPSTART setting of 100 and a LOOPLENGTH setting of 950, that's a total song length of 1050.

To fix this, check to make sure that the sum of the LOOPSTART and LOOPLENGTH doesn't exceed the physical size of the track.

## My loop points are all weird. They worked just fine in Audacity/BrawlBox/whatever! Why is it looping back too soon/late?

This may be caused by Unity changing the track's frequency while you weren't looking. In my experience, using a weird frequency like 28637 Hz may cause Unity to go, "lol, nope!" and change it to something more normal like 32 kHz. The track ends up sounding more-or-less the same, but it does invalidate your old loop points.

There is an outstanding issue for this (#16). Until it's fixed, the simplest solution is to open the sound file up in Audacity or the like and export it again with a standard frequency. The round options Audacity suggests (32 kHz, 44.1 kHz, 48 kHz, etc.) are probably safe bets.

From there, multiply the loop points you calculated by the ratio of the new frequency and the old one, or

new point = old point * new frequency / old frequency

And then modify the original metadata or override them in Unity with those new values, and it should work as expected again.