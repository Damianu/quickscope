pkgname=quickscope
pkgver=1.0.0
pkgrel=1
pkgdesc="Launch gamescope sessions on an isolated TTY"
arch=('any')
url="https://github.com/yourusername/quickscope"
license=('GPL-3.0-or-later')
depends=('bash' 'gamescope' 'util-linux')
source=("quickscope"
        "config"
        "jupiter-biosupdate"
        "steamos-select-branch"
        "steamos-session-select"
        "steamos-update"
        "steamos-set-timezone")
sha256sums=('e63572d44302e5b1388efa8edf938e061495015edcd4e11c362bdb28a0d47929'
            'dc31051617c9cea05b7e56427bfd19d3031dccaaa3de70666506fb5b8bad8ffd'
            'a2442955bb70d56c49e669a41074881db5655863f90bb643ed49c9d78627560c'
            '10c89c6c096eeae7081999a855357afec35248e3653a7349fcb7e3b4cc4fdfa0'
            '48027c60ac5bc7cb6b3a34d16d86d955adfcd86b67d56b48808aba71bff4edbc'
            '4a8b6961ea0b7d20be739624e279ce946804b8e6a6ec7ce1a21f9f34715fbce9'
            '49eae793f75e76ccfdb75a3d6cd990ed2dc8833dcbca8b69005eeba896c2666b')

package() {
    # 1. Core tool installation
    install -Dm755 "${srcdir}/quickscope" "${pkgdir}/usr/bin/quickscope"
    install -Dm644 "${srcdir}/config" "${pkgdir}/usr/share/quickscope/config"

    # 2. Main bin helpers (Permissions: 755)
    install -Dm755 "${srcdir}/jupiter-biosupdate" "${pkgdir}/usr/bin/jupiter-biosupdate"
    install -Dm755 "${srcdir}/steamos-select-branch" "${pkgdir}/usr/bin/steamos-select-branch"
    install -Dm755 "${srcdir}/steamos-session-select" "${pkgdir}/usr/bin/steamos-session-select"
    install -Dm755 "${srcdir}/steamos-update" "${pkgdir}/usr/bin/steamos-update"

    # 3. Polkit helpers (Installing the identical files a second time into the polkit dir)
    install -Dm755 "${srcdir}/jupiter-biosupdate" "${pkgdir}/usr/bin/steamos-polkit-helpers/jupiter-biosupdate"
    install -Dm755 "${srcdir}/steamos-set-timezone" "${pkgdir}/usr/bin/steamos-polkit-helpers/steamos-set-timezone"
    install -Dm755 "${srcdir}/steamos-update" "${pkgdir}/usr/bin/steamos-polkit-helpers/steamos-update"
}
