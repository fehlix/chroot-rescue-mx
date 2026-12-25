# chroot-rescue-mx - staging builds

This branch holds signed test builds only (its own history, never merged).

- `debs/` the current build (signed upload set: .dsc, .tar.xz, .deb, .buildinfo, .changes)
- `archive/` previous builds

Source code: branch `master` (and the PR branches) of this repository.

Check and install:

```
gpg --verify chroot-rescue_*_all.changes
dscverify chroot-rescue_*.dsc
sudo apt install ./chroot-rescue-mx_*_all.deb
```
