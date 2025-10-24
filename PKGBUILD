pkgname=kio
pkgver=6.19.0
pkgrel=1
pkgdesc="Resource and network access abstraction"
arch=('x86_64')
url="https://community.kde.org/Frameworks"
license=(
    'LGPL-2.0-only'
    'LGPL-3.0-only'
)
groups=('kf6')
depends=(
    'acl'
    'gcc-libs'
    'glibc'
    'karchive'
    'kauth'
    'kbookmarks'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kcoreaddons'
    'kcrash'
    'kdbusaddons'
    'kded'
    'kguiaddons'
    'ki18n'
    'kiconthemes'
    'kitemviews'
    'kjobwidgets'
    'kservice'
    'kwallet'
    'kwidgetsaddons'
    'kwindowsystem'
    'libxml2'
    'libxslt'
    'qt6-qtbase'
    'solid'
    'util-linux-libs'
)
makedepends=(
    'cmake'
    'doxygen'
    'extra-cmake-modules'
    'kdoctools'
    'qt6-qttools'
)
source=(https://download.kde.org/stable/frameworks/${pkgver%.*}/${pkgname}-${pkgver}.tar.xz)
sha256sums=(06de4ce5c91aac91a127c50bd9caad6fbdef26c6c86164ed28a546a8e4cf0567)

build() {
    cd ${pkgname}-${pkgver}

local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D CMAKE_SKIP_INSTALL_RPATH=ON
        -D BUILD_TESTING=OFF
    )

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
