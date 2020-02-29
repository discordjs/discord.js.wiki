This document serves as an internal reference for things to be done when releasing a new discord.js version.

### Before the release:
- Make sure all the changes that were supposed to be in the release are in the release
  - If releasing a major version, make sure all the deprecations were removed
- Make sure all the changes match semver (no breaking changes in minor, no interface changes in patch)
- Make sure all non-stable notes and links in the readme and documenation are either updated or removed (for example `npm i discordjs/discord.js` -> `npm i discord.js`)
- Make sure necessary edits and additions were done in `/docs/general/{Updating.md, Welcome.md}`

### During the release:
- ***Make sure the typings are up to date***
- Lock `package.json` dependencies
- Update `package.json` version
- Merge master to stable
- Prepare a tag + release on GitHub and attach the changelog
- Release a new version to NPM

### Once this is all done:
- Make an announcement in #announcements on the discord.js server
- Make an announcement in #js_discord-js on Discord API