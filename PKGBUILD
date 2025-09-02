pkgname=quota-tools
pkgver=4.10
pkgrel=1
pkgdesc="Tools to manage kernel-level quotas in Linux"
arch=('x86_64')
url="https://sourceforge.net/projects/linuxquota"
license=('GPL-2.0-or-later')
depends=(
    'dbus'
    'e2fsprogs'
    'glibc'
    'libldap'
    'libnl'
    'libtirpc'
)
makedepends=('rpcsvc-proto')
backup=(
    etc/quotagrpadmins
    etc/quotatab
    etc/warnquota.conf
)
source=(https://downloads.sourceforge.net/sourceforge/linuxquota/quota-$pkgver.tar.gz)
sha256sums=(a04a0cafca29c15be8b6ac660e06188bccb802c19efe2e7c19ed7f3d667ecf5e)

build() {
    cd quota-${pkgver}

    local configure_args=(
        --sysconfdir=/etc
        ${configure_options}
    )

    ./configure "${configure_args[@]}"

    make
}

package() {
    cd quota-${pkgver}

    make DESTDIR=${pkgdir} install

    # remove conflicts with glibc
    rm -r ${pkgdir}/usr/include
}
