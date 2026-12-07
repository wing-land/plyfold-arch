pkgname=plyfold
pkgver=0.15.0
pkgrel=1
pkgdesc='Desktop workspace for running coding agents side by side'
arch=('x86_64')
url='https://github.com/Tettu0530/plyfold'
license=('MIT')
depends=('dbus' 'git' 'glibc' 'gtk3' 'libayatana-appindicator' 'librsvg' 'webkit2gtk-4.1' 'xdotool')
makedepends=('nodejs' 'npm' 'rust')
optdepends=('npm: npx-based agents such as Codex and Claude Code'
            'org.freedesktop.secrets: API key storage'
            'github-cli: create pull requests from the Git pane')
# Rust's LLD cannot link the GCC LTO objects built by ring.
options=('!lto')
source=("$pkgname-$pkgver.tar.gz::https://codeload.github.com/Tettu0530/plyfold/tar.gz/refs/tags/v$pkgver"
        'plyfold.desktop'
        'disable-self-update.patch')
sha256sums=('1276581efc7bc31f8959822b7709a39856674ed9075e9f4ba5011d9af27c00ff'
            'a6ffdb2596f8c5f3ab8577f5c748b0728bf2b9b1364c12bb8f36b9741c782a0a'
            'dbacb2e0601f4373c5915f14e7e3d963641e09d70e1ed5ef7d9d02820571c4bb')

prepare() {
  cd "$pkgname-$pkgver"
  patch -Np1 -i "$srcdir/disable-self-update.patch"
}

build() {
  cd "$pkgname-$pkgver/apps/desktop"
  export CARGO_TARGET_DIR="$srcdir/cargo-target"
  export VITE_PLYFOLD_SYSTEM_PACKAGE=1

  npm ci --include=dev --no-audit --no-fund
  npm run tauri build -- --no-bundle -- --locked
}

package() {
  cd "$pkgname-$pkgver"

  install -Dm755 "$srcdir/cargo-target/release/plyfold-desktop" "$pkgdir/usr/bin/plyfold"
  install -Dm644 "$srcdir/plyfold.desktop" "$pkgdir/usr/share/applications/plyfold.desktop"
  install -Dm644 apps/desktop/src-tauri/icons/128x128.png "$pkgdir/usr/share/icons/hicolor/128x128/apps/plyfold.png"
  install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"

  # Tauri resolves Linux resources under /usr/lib/<productName>.
  install -d "$pkgdir/usr/lib/Plyfold"
  cp -a --no-preserve=ownership apps/desktop/src-tauri/resources/artifact "$pkgdir/usr/lib/Plyfold/"
}
