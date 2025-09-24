pkgname=libinput
pkgver=1.29.1
pkgrel=1
pkgdesc="Input device management and event handling library"
arch=('x86_64')
url="https://wayland.freedesktop.org/libinput/doc/${pkgver}/"
license=('MIT')
depends=(
    'glibc'
    'libevdev'
    'libwacom'
    'mtdev'
    'systemd-libs'
)
makedepends=(
    'check'
    'gtk4'
    'meson'
    'wayland-protocols'
)
source=(https://gitlab.freedesktop.org/libinput/libinput/-/archive/${pkgver}/${pkgname}-${pkgver}.tar.gz)
sha256sums=(98bb615d98ddc4607bddb13a7b7550d129eb8cd16f86cd5ca090207bc46b488b)

build() {
    cd ${pkgname}-${pkgver}

    local meson_args=(
        -D tests=false
        -D documentation=false
        -D udev-dir=/usr/lib/udev
    )

    ${meson_options} "${meson_args[@]}"

    ${meson_build}
}

package() {
    cd ${pkgname}-${pkgver}

    ${meson_install} ${pkgdir}
}

