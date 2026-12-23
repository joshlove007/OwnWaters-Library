# OwnWaters Library

App recipes for [Rigging](https://github.com/joshlove007/Rigging)'s Library. Rigging sets up your cloud and keeps it running: pick an app, answer up to three questions, approve one plan, and Rigging installs it, gives it a name and a certificate, and keeps it healthy.

Part of [OwnWaters](https://github.com/joshlove007/OwnWaters).

## Status

Empty for now. The recipe format and the first recipes are defined in Rigging's Library design (`docs/design-library.md`). Recipes land here once that design is merged.

## Rules for what goes in

- **Clean room.** Recipes are written here, or imported only from catalogs licensed Apache-2.0 or MIT, with their copyright notice kept in `NOTICE`. Nothing is copied from GPL, AGPL or unlicensed catalogs.
- **Pinned.** Every image is pinned by digest. Rigging never pulls anything a recipe doesn't name.
- **Small.** At most three questions per recipe. Everything else has a sensible default.
- **No secrets.** Recipes never contain passwords or keys. Rigging generates them on its agent when an app is installed.
- **Signed releases.** Release catalogs are signed (see Rigging's Library design). Unsigned local recipes work only in development builds.

## License

Apache-2.0. See `LICENSE`.
