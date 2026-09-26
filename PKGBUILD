# Maintainer: Berk Küçük <dev.berkkucukk@gmail.com>

pkgname=mazelinux-keyring
pkgver=20260720
pkgrel=2
pkgdesc="Maze Linux PGP keyring for signed packages"
arch=('any')
url="https://mazelinux.berkkucukk.com.tr"
license=('GPL-3.0-only')
install=mazelinux-keyring.install

source=(
    'mazelinux.gpg'
    'mazelinux-trusted'
)
sha256sums=(
    'af4be6bc65837ee4280ee369a3e86f6f37f491571ee54e57b9f24b02c8810afc'
    '662cc78a744b93dd4b75ef0d237ac75ae3384867beb072c97c69002148472333'
)

package() {
    install -dm755 "${pkgdir}/usr/share/pacman/keyrings"

    install -m644 mazelinux.gpg "${pkgdir}/usr/share/pacman/keyrings/"
    install -m644 mazelinux-trusted "${pkgdir}/usr/share/pacman/keyrings/"
}
