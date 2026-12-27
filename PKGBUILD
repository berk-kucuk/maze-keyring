# Maintainer: Berk Küçük <dev.berkkucukk@gmail.com>

pkgname=mazelinux-keyring
pkgver=20261226
pkgrel=1
pkgdesc="Maze Linux PGP keyring for signed packages"
arch=('any')
url="https://mazelinux.com.tr"
license=('GPL-3.0-only')
options=('!debug')
install=mazelinux-keyring.install

source=(
    'mazelinux.gpg'
    'mazelinux-trusted'
)
sha256sums=(
    '8da13d89a0282ba145fc353e6af4620a22125eb15e9e2b5f1869307a501fb469'
    'b4b9d001d016b9ce8bd697757c06be2cea88e48d989b1f791f333ae59e16eb9c'
)

package() {
    install -dm755 "${pkgdir}/usr/share/pacman/keyrings"

    install -m644 mazelinux.gpg "${pkgdir}/usr/share/pacman/keyrings/"
    install -m644 mazelinux-trusted "${pkgdir}/usr/share/pacman/keyrings/"
}
