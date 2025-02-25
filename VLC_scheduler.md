I wanted to create a python program that could control VLC.
Kind of like a Plex server, the main idea is to run the program on a raspberry pi,
that has a hard drive with a database or library of media.

The raspberry pi would be on 24hr/7 days a week, 
and you could decide what folders to play depending on what time of the day it was.

A few use cases are:
- for a bar or public area, to have a rolling stream of shows or movies or media, always on so that someone who comes and sits in a dentist's office, or doctor's office, would have something to entertain them.
- to entertain a child, if you have a database or library of TV shows you approve of, so the child doesn't binge watch all the shows at once, you teach them that every day, at 15:00 there is a cartoon or some such show that will play.
- To entertain seniors, who can no longer change the channel or operate a TV, the VLC scheduler can play a variety of shows, based on a schedule so that every day, at a certain time, the same shows will be shown so that the senior can associate a time of day with a TV show currently playing.

Some of the features are:
- A GUI interface for easy management and visualization.
- You can plan which media is being played at what time based on an .ini import file,
this way edit the file to determine the daily schedule and paths to select which media to be shown at what time.
- lastly a nice to have feature is that management and status page accessible via webhooks so you can see a current status of the media player, what is being played, a log if anything goes wrong.

