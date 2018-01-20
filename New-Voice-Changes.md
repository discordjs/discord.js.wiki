For Discord.js v12, we're aiming to take another look at how we handle voice and try and make it a lot more stable.

## Unified Play
Playing audio streams is now a lot simpler and aims to remove a lot of clutter from our internals:

```js
// old
connection.playStream(stream, options);
connection.playArbitraryInput(stream, options);
connection.playFile(stream, options);
// voice rewrite:
connection.play(stream, options);

// old
connection.playBroadcast(broadcast, options);
// voice rewrite:
connection.play(broadcast, options);

// old
connection.playOpusStream(stream, options);
// voice rewrite:
connection.play(stream, { type: 'opus', ...options });
```

## Performance Improvements & Webm/Ogg Demuxing
Aside from refactoring our internal code, [`prism-media`](https://github.com/hydrabolt/prism-media) has been redesigned to give a much more performance-friendly experience when playing audio over a voice connection. If you aren't already aware, from v11.1.0, prism-media was made to remove bloat from discord.js internals; all the CPU-intensive audio transcoding work is done in prism-media.

The most exciting news is that the new update to prism brings giant performance benefits for `webm` and `ogg` streams using the opus encoding (applicable to most ytdl streams!). It means that the stream no longer has to be piped through ffmpeg and can be demuxed natively in prism instead, having a much smaller impact on performance and memory. The only drawback is that discord.js doesn't currently support altering the volume of such streams. However, you can use the prism-media module to create a demuxer stream and volume transform stream to achieve this. It is opt-in and you can take advantage of it like so:

```js
// New, performance-friendly stream playing:
connection.play(oggStream, { type: 'ogg/opus' });
connection.play(webmStream, { type: 'webm/opus' });

// Old stream playing, but you get to alter the volume:
connection.play(oggStream);
connection.play(webmStream);
```

## Rewritten Broadcasts
Broadcast logic has been completely rewritten and is a lot cleaner now; expect fewer bugs and performance improvements!

## Another look at voice receiving
Voice receiving is still being rewritten!