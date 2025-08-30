pkgname=bc
pkgver=7.1.0
pkgrel=1
pkgdesc="Implementation of dc and POSIX bc with GNU extensions"
arch=('x86_64')
url="https://github.com/gavinhoward/bc"
license=('BSD-2-Clause')
depends=(
    'glibc'
    'libedit'
)
options=('!makeflags')
source=(https://github.com/gavinhoward/bc/releases/download/${pkgver}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(1f13663ba0f2435b684321714a4d0b9fff32bb951fc78dc7424cd69bba5c0d3a)

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --prefix=/usr
        --libdir=/usr/lib64
        -p GNU -e -G -sbc.banner -sdc.tty_mode
        CFLAGS="${CFLAGS} -O3"
    )

     CC="${CHOST}-gcc -std=c99" ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
