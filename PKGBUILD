# Maintainer: Your Name <you@example.com>
pkgname=cuplivo-bin
pkgver=6.5.0
_pkgbuild=20  # build suffix from release asset (6.5.0+20)
pkgrel=1
pkgdesc="LLM chat client (Kelivo fork) with P2P sync and other features"
arch=('x86_64')
url="https://github.com/cuplivo/cuplivo"
license=('AGPL-3.0-only')
depends=('gtk3' 'gst-plugins-base' 'libsecret' 'libkeybinder3' 'libayatana-appindicator' 'libayatana-indicator' 'ayatana-ido' 'hicolor-icon-theme')
source=("https://github.com/cuplivo/cuplivo/releases/download/v$pkgver/Cuplivo_linux_$pkgver+$_pkgbuild-NoImpeller.tar.gz"
        "https://raw.githubusercontent.com/kam0797/cuplivo-aur/main/cuplivo.desktop")
sha256sums=('9bf6c6b32fefac61917ef13d5945ca1cb4c95ff3b5c2c217a57de56133886073'
            '683261f7ee6501266168f3db991b6a2613a9effc7d8ffa72d561bb3f5bca1362')

package() {
  # Flutter bundle: binary + lib/ + data/ must stay together
  # (bundled .so files are found via $ORIGIN/lib rpath)
  install -d "$pkgdir/opt/cuplivo"
  install -Dm755 "$srcdir/cuplivo" "$pkgdir/opt/cuplivo/cuplivo"
  cp -a "$srcdir/lib" "$pkgdir/opt/cuplivo/"
  cp -a "$srcdir/data" "$pkgdir/opt/cuplivo/"

  patchelf --set-rpath '$ORIGIN' "$pkgdir/opt/cuplivo/lib/"*.so

  install -Dm644 "$srcdir/data/flutter_assets/assets/app_icon.png" \
    "$pkgdir/usr/share/icons/hicolor/1024x1024/apps/cuplivo.png"

  install -Dm644 "$srcdir/cuplivo.desktop" "$pkgdir/usr/share/applications/cuplivo.desktop"

  install -d "$pkgdir/usr/bin"
  ln -s "/opt/cuplivo/cuplivo" "$pkgdir/usr/bin/cuplivo"
}
