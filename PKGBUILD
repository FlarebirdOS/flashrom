pkgname=flashrom
pkgver=1.6.0
pkgrel=1
pkgdesc="Utility for reading, writing, erasing and verifying flash ROM chips"
arch=('x86_64')
url="https://www.flashrom.org/"
license=('GPL-2.0-or-later')
depends=(
    'libftdi'
    'libusb'
    'openssl'
    'pciutils'
)
makedepends=(
    'cmocka'
    'git'
    'meson'
    'python-sphinx'
)
source=(git+ssh://git@github.com/flashrom/flashrom.git#tag=v${pkgver})
sha256sums=(2e27f7b13161c03d1ccec0de14601722f6114214555c7f025a5d91f08259eb38)

prepare() {
    cd ${pkgname}

    sed -i 's#GROUP="plugdev"#TAG+="uaccess"#g' util/flashrom_udev.rules
}

build() {
    cd ${pkgname}

    local meson_args=(
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}

    ${meson_install} ${pkgdir}

    install -Dm644 util/flashrom_udev.rules ${pkgdir}/usr/lib/udev/rules.d/70-flashrom.rules
}
