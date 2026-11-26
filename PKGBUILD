# Maintainer: Berk Küçük <dev.berkkucukk@gmail.com>

pkgname=mazelinux-keyring
pkgver=20261126
pkgrel=1
pkgdesc="Maze Linux PGP keyring for signed packages"
arch=('any')
url="https://mazelinux.berkkucukk.com.tr"
license=('GPL-3.0-only')
options=('!debug')
install=mazelinux-keyring.install

source=(
    'mazelinux.gpg'
    'mazelinux-trusted'
)
sha256sums=(
    '6d31c7c27479cefa0f495c1edd581108fe1e8b941a63f77372a1ff3c511f2d95'
    '662cc78a744b93dd4b75ef0d237ac75ae3384867beb072c97c69002148472333'
)

package() {
    install -dm755 "${pkgdir}/usr/share/pacman/keyrings"

    install -m644 mazelinux.gpg "${pkgdir}/usr/share/pacman/keyrings/"
    install -m644 mazelinux-trusted "${pkgdir}/usr/share/pacman/keyrings/"
}
