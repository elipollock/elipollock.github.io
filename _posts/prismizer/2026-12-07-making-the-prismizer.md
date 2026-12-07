---
layout: post
title:  "The Prismizer: Harmonizing With Yourself"
---

In 2016, I moved to the Boston area for graduate school, and Bon Iver's album 22, a Million came out. Amidst the turmoil of adjusting to my new environment, I found comfort in some of the experimental tracks on the album, in particular the song "715 – CRΣΣKS." This song features a prismizer vocal effect, where Justin Vernon's autotuned voice split across different frequencies. For years I wanted to try the effect myself, but never enough to pay for the necessary software and learn how to set it up.
Another thing I wanted to do since moving to Boston was join a band and play in Somerville's annual Porchfest. That finally happened this year, when I formed a band with friends at my co-working space. We played Porchfest 2026, and have done a few smaller shows as well.

For our most recent show, I decided that I wanted to finally try gettng a prismizer effect for my vocals on a few songs. As it turns out, Claude Fable 5.2 has no problem building a standalone app from scratch. [The result was this live performance of "715 – CRΣΣKS."](https://photos.app.goo.gl/YqwXbZDjFmTQeen78). I'm also releasing the app for free so anyone can use it at [elibpollock.com/prismizer](/prismizer/).

The best way to use it is with the downloadable .exe, though it runs only on Windows machines. It uses native ASIO drivers to reduce latency, making it useful for live performance. I also have a version hosted on my site here, though
The app is designed for the Akai MPK Mini, a common MIDI controller. It could be extended to any MIDI controller, but that's the one I have. I also use a Focusrite USB audio interface to connect a microphone and speakers.

For demo purposes, there's also a browser version. The latency is much more noticeable, but it's still fun to play around with. You don't even really need a MIDI controller: you can play notes with a typing keyboard or press keys on the piano shown in the app.

The code for both versions is on [GitHub](https://github.com/elipollock/prismizer).


<!-- To embed a player instead, upload the video to YouTube, delete the link above,
     remove this comment's markers, and replace VIDEO_ID with the ID from the YouTube URL:

<iframe width="560" height="315" style="max-width: 100%;"
  src="https://www.youtube-nocookie.com/embed/VIDEO_ID"
  title="Prismizer demo" frameborder="0" allowfullscreen></iframe>
-->
