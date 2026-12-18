# ttcb — TizenTube Cobalt build

The TizenTube userscript from [randomHardRich/TizenTube](https://github.com/randomHardRich/TizenTube)
(upstream TizenTube plus one-click OK pause and adjustable thumbnail size), served at a
short address so a patched TizenTube Cobalt app can load it:

    https://cdn.jsdelivr.net/gh/randomHardRich/ttcb/dist/userScript.js

The repo name is kept to 4 letters on purpose: the address must be exactly as long as
the official one baked into the app. Do not rename this repo and do not add git tags
(jsDelivr would then serve the tag instead of the latest commit).

`dist/userScript.js` is copied daily from the fork's `tizenbrew` branch. Do not edit it here.
