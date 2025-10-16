pkgname=vid.stab
pkgver=1.1.1
pkgrel=1
pkgdesc="Video stabilization library"
arch=('x86_64')
url='http://public.hronopik.de/vid.stab'
license=(GPL-2.0-or-later)
depends=(
    'gcc-libs'
    'glibc'
)
makedepends=(
    'cmake'
    'git'
    'ninja'
)
source=(git+ssh://git@github.com/georgmartius/vid.stab.git#tag=90c76aca2cb06c3ff6f7476a7cd6851b39436656)
sha256sums=(be0c62854938b275d49192135e71a84d84cb346440947837ba15e2e82d4bfee3)

pkgver() {
    cd ${pkgname}

    git describe --tags | sed 's/^v//'
}

build() {
    cd ${pkgname}

    local cmake_args=(
        -B flarebird-build
        -G Ninja
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D CMAKE_INSTALL_LIBDIR=lib64
        -D CMAKE_POLICY_VERSION_MINIMUM=3.5
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
