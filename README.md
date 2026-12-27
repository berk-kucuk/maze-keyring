# mazelinux-keyring

The PGP key that signs the `[mazelinux]` repository and every package in it,
packaged the way `archlinux-keyring` is.

| | |
|---|---|
| Key | `Berk Kucuk (maze linux key) <berkkucukk@proton.me>` |
| Fingerprint | `7C4D 515A 6B93 0CB0 4794  CEF6 147C 8159 B3E2 EE5F` |
| Expires | never |

On install and upgrade the package runs `pacman-key --populate mazelinux`,
which imports `/usr/share/pacman/keyrings/mazelinux.gpg` and locally signs
every key listed by full fingerprint in `mazelinux-trusted` (a
`mazelinux-revoked` list is honoured the same way, the mechanism for retiring
a key). A key extension or a new key therefore reaches every machine through a
normal `pacman -Syu`.

The key has to be trusted once by hand before the first install from the
repository (step 1 below); from then on this package keeps it current.

## Installation

### From the Maze repository

**On Maze Linux** the repository is already configured:

```bash
sudo pacman -S mazelinux-keyring
```

**On Arch Linux and Arch-based distributions**, add the repository once:

1. Import and trust the Maze signing key:

   ```bash
   curl -O https://repo.mazelinux.com.tr/packages/mazelinux.gpg
   gpg --show-keys --with-fingerprint mazelinux.gpg
   sudo pacman-key --add mazelinux.gpg
   sudo pacman-key --lsign-key 7C4D515A6B930CB04794CEF6147C8159B3E2EE5F
   ```

   The fingerprint `gpg` prints must be `7C4D 515A 6B93 0CB0 4794  CEF6 147C 8159 B3E2 EE5F`.

2. Add the repository to the end of `/etc/pacman.conf`:

   ```ini
   [mazelinux]
   SigLevel = Required DatabaseOptional
   Server = https://repo.mazelinux.com.tr/packages
   Server = https://repo2.mazelinux.com.tr/packages
   ```

3. Sync and install:

   ```bash
   sudo pacman -Syu mazelinux-keyring
   ```

Remove with `sudo pacman -Rns mazelinux-keyring`. The key stays in pacman's
keyring, so the repository keeps working. If you removed `[mazelinux]` from
`/etc/pacman.conf` too, delete the key with
`sudo pacman-key --delete 7C4D515A6B930CB04794CEF6147C8159B3E2EE5F`.

### Build from source

```bash
sudo pacman -S --needed base-devel git
git clone https://github.com/berk-kucuk/maze-keyring.git
cd maze-keyring
makepkg -si
```

## License

Copyright © 2026 Berk Küçük

Released under the GNU General Public License v3.0 — see [LICENSE](LICENSE).
