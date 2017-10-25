For Discord.js v12, we're aiming to take another look at how we handle voice and try and make it a lot more stable. We're hoping not to make any breaking changes and bring a ton of improvements!

Aside from refactoring our internal code, [`prism-media`](https://github.com/hydrabolt/prism-media) is also going to be updated to (hopefully) give you a much more performance-friendly experience when playing audio over a voice connection. 

If you don't already know, prism-media was created to try and remove bloat from discord.js. We moved our audio transcoding code (at the time, just relating to FFmpeg) to prism. This means that we could fix any transcoding related issues without having to release a new version of discord.js, and also tidied up our internal code quite a bit.

There's a new update coming to prism that should bring big performance benefits. You can now pass in OggOpus streams and play them without the need for FFmpeg, which should drastically cut CPU performance. We're hoping to add support for different formats without the need for FFmpeg soon, but this is the biggest one we have now!