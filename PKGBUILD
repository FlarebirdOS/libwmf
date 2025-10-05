pkgname=libwmf
pkgver=0.2.13
pkgrel=1
pkgdesc="A library for reading vector images in Microsoft's native Windows Metafile Format (WMF)"
arch=('x86_64')
url="https://github.com/caolanm/libwmf"
license=('LGPL-2.1-or-later')
depends=(
    'expat'
    'freetype2'
    'glibc'
    'libjpeg-turbo'
    'libpng'
    'libx11'
    'zlib'
)
makedepends=('gdk-pixbuf')
source=(https://github.com/caolanm/libwmf/archive/v${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(18ba69febd2f515d98a2352de284a8051896062ac9728d2ead07bc39ea75a068)

prepare() {
    cd ${pkgname}-${pkgver}

    autoreconf -fi
}

build() {
    cd ${pkgname}-${pkgver}

    local configure_args=(
        --disable-static
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd ${pkgname}-${pkgver}

    make DESTDIR=${pkgdir} install
}
