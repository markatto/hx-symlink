pkgname=hx-symlink
pkgver=1.0
pkgrel=1
pkgdesc="Symlink hx to helix"
arch=('any')
license=('MIT')
depends=('helix')

package() {
    install -d "$pkgdir/usr/bin"
    ln -s helix "$pkgdir/usr/bin/hx"
}
