pkgname=zix
pkgver=0.6.2
pkgrel=1
pkgdesc="A lightweight C99 portability and data structure library"
arch=('x86_64')
url="https://gitlab.com/drobilla/zix"
license=('0BSD OR ISC')
depends=(
    'glib2'
    'glibc'
)
makedepends=('meson')
source=(https://gitlab.com/drobilla/zix/-/archive/v${pkgver}/${pkgname}-v${pkgver}.tar.gz)
sha256sums=(caa1435c870767e12f71454e8b17e878fa9b4bb35730b8f570934fb7cb74031c)

build() {
    cd ${pkgname}-v${pkgver}

    local meson_args=(
        -D docs=disabled
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-v${pkgver}

    ${meson_install} ${pkgdir}
}
