# ncbudd/wizarr

A thin fork of [Wizarr](https://github.com/wizarrrr/wizarr): each upstream release plus a few changes that are
also open as pull requests upstream. Use the official image unless you need one of these.

- Branch `stack`: an upstream release plus our commits, nothing else.
- Image: `ghcr.io/ncbudd/wizarr:<upstream tag>` (and `:stack` for the newest build), built by
  `.github/workflows/build.yml` on this branch whenever upstream publishes a release.
- When upstream merges one of the changes, its commit drops out of `stack`. When none are left, switch back
  to the official image.

Current changes (see `git log stack ^upstream/main`):

- fix(audiobookshelf): grant the e-reader permission to new users (wizarrrr/wizarr#1522)
- fix(kavita): give invited users every library when none is picked, and roles that follow the invite (wizarrrr/wizarr#1537)
- feat(media): add Aurral as a media server (wizarrrr/wizarr#1538)
