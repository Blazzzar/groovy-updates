# groovy-updates

The public update channel ("shelf") for the **Groovy** WordPress plugin
(slug `groovy`) — served by GitHub Pages at
`https://blazzzar.github.io/groovy-updates/`.

Sites running Groovy read `groovy.json` (which versions exist on the
`stable` and `beta` tracks, plus retained releases for one-click
rollback) and download the built zips from `zips/`.

Groovy is private, so its zips lie here sealed: only the site they were
made for can open them. The source lives in the private
[`groovy`](https://github.com/Blazzzar/groovy) repo.

**Don't edit this repo by hand** — `bin/publish-channel.sh` in the code
repo writes the manifest, adds the new zip, trims retention to the last
5 releases, and prunes unreferenced zips.
