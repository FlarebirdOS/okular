pkgname=okular
pkgver=25.08.2
pkgrel=1
pkgdesc="Document Viewer"
arch=('x86_64')
url="https://apps.kde.org/okular"
license=(
    'GPL-2.0-or-later'
    'LGPL-2.0-or-later'
)
groups=('kde-applications' 'kde-graphics')
depends=(
    'discount'
    'djvulibre'
    'freetype2'
    'gcc-libs'
    'glibc'
    'plasma-activities'
    'karchive'
    'kbookmarks'
    'kcolorscheme'
    'kcompletion'
    'kconfig'
    'kconfigwidgets'
    'kcoreaddons'
    'kcrash'
    'ki18n'
    'kiconthemes'
    'kio'
    'kitemviews'
    'kparts'
    'kpty'
    'ktextwidgets'
    'kwallet'
    'kwidgetsaddons'
    'kwindowsystem'
    'kxmlgui'
    'libkexiv2'
    'libspectre'
    'libtiff'
    'phonon'
    'poppler-qt'
    'purpose'
    'qt6-qtbase'
    'qt6-qtdeclarative'
    'qt6-qtspeech'
    'qt6-qtsvg'
    'threadweaver'
    'zlib'
)
makedepends=(
    'cmake'
    'ebook-tools'
    'extra-cmake-modules'
    'kdegraphics-mobipocket'
    'kdoctools'
)
source=(https://download.kde.org/stable/release-service/${pkgver}/src/${pkgname}-${pkgver}.tar.xz)
sha256sums=(de401cd34376d678a16a361473514844f78800b398e3b0db6bde85a09e635392)

build() {
    cd ${pkgname}-${pkgver}

    local cmake_args=(
        -B flarebird-build
        -D CMAKE_BUILD_TYPE=Release
        -D CMAKE_INSTALL_PREFIX=/usr
        -D KDE_INSTALL_LIBDIR=lib64
        -D KDE_INSTALL_LIBEXECDIR=libexec
        -D BUILD_TESTING=OFF
        -D FORCE_NOT_REQUIRED_DEPENDENCIES="${SKIP_OPTIONAL}"
        -W no-dev
    )

    SKIP_OPTIONAL='Discount;DjVuLibre;EPub;LibSpectre'

    cmake "${cmake_args[@]}"

    cmake --build flarebird-build
}

package() {
    cd ${pkgname}-${pkgver}

    DESTDIR=${pkgdir} cmake --install flarebird-build
}
