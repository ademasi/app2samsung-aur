# Maintainer: Alexandre Demasi <alexandre.demasi@gmail.com>
pkgname=apps2samsung
pkgver=2.5.3
pkgrel=1
pkgdesc="One-click app installer for Samsung TVs, projectors and smart monitors (Tizen) - Jellyfin, Moonlight, and the community catalog"
arch=('x86_64' 'aarch64')
url="https://github.com/Apps2Samsung/Apps2Samsung"
license=('MIT')
depends=('glibc' 'gcc-libs' 'zlib' 'icu' 'fontconfig' 'libx11')
makedepends=('dotnet-sdk-8.0')
conflicts=('apps2samsung-bin')
options=('!strip' '!debug')
source=("$pkgname-$pkgver.tar.gz::$url/archive/refs/tags/v$pkgver.tar.gz")
sha256sums=('d34d056b64da4e5442803e6dccf318f710313724369fb8fe057cb62d82c6147e')

prepare() {
    cd "Apps2Samsung-$pkgver"

    # Upstream writes logs, settings, generated certificates, sdb and
    # downloads next to the binary, which crashes when installed in a
    # root-owned /opt. Redirect all of it to the XDG data dir
    # (~/.local/share/Apps2Samsung).
    sed -i 's|public static readonly string FolderPath = AppContext\.BaseDirectory;|public static readonly string FolderPath = Path.Combine(Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData, Environment.SpecialFolderOption.Create), "Apps2Samsung");|' \
        Jellyfin2Samsung-CrossOS/Helpers/AppSettings.cs
    grep -q 'LocalApplicationData' Jellyfin2Samsung-CrossOS/Helpers/AppSettings.cs

    # These write log files relative to AppContext.BaseDirectory; point them
    # at the data dir instead. UpdaterService is left alone on purpose: there
    # BaseDirectory really means the install dir, and its writability check
    # correctly disables self-update for a pacman-managed /opt.
    local f
    for f in Program.cs ViewModels/AppSettingsViewModel.cs \
             Helpers/Core/ProcessHelper.cs Helpers/API/TizenApiClient.cs; do
        sed -i 's|AppContext\.BaseDirectory|global::Apps2Samsung.Helpers.AppSettings.FolderPath|g' \
            "Jellyfin2Samsung-CrossOS/$f"
        grep -q 'AppSettings\.FolderPath' "Jellyfin2Samsung-CrossOS/$f"
    done

    # The app expects its bundled assets in the (now per-user) data dir and
    # writes generated certificates next to them, so seed missing files from
    # the read-only copy in /opt at launch.
    cat > apps2samsung.sh <<'EOF'
#!/bin/sh
data="${XDG_DATA_HOME:-$HOME/.local/share}/Apps2Samsung"
mkdir -p "$data"
cp -r --update=none /opt/apps2samsung/Assets "$data/"
exec /opt/apps2samsung/Apps2Samsung "$@"
EOF

    cat > apps2samsung.desktop <<EOF
[Desktop Entry]
Name=Apps2Samsung
Comment=Install Jellyfin and other apps on Samsung Tizen devices
Exec=apps2samsung
Icon=apps2samsung
Terminal=false
Type=Application
Categories=Utility;
StartupWMClass=Apps2Samsung
EOF
}

build() {
    cd "Apps2Samsung-$pkgver"
    export DOTNET_CLI_TELEMETRY_OPTOUT=1 DOTNET_NOLOGO=1
    export NUGET_PACKAGES="$srcdir/nuget"

    local rid
    case "$CARCH" in
        x86_64)  rid=linux-x64 ;;
        aarch64) rid=linux-arm64 ;;
    esac

    # same publish flags as upstream's release workflow
    dotnet publish Jellyfin2Samsung-CrossOS/Apps2Samsung.csproj \
        -c Release -r "$rid" -p:SelfContained=true \
        -p:DebugType=none -p:DebugSymbols=false -o publish
}

package() {
    cd "Apps2Samsung-$pkgver"

    install -d "$pkgdir/opt/apps2samsung"
    cp -r publish/. "$pkgdir/opt/apps2samsung/"
    rm -f "$pkgdir/opt/apps2samsung/"*.pdb "$pkgdir/opt/apps2samsung/"*.desktop
    # binaries for other platforms can never run on Arch
    rm -rf "$pkgdir/opt/apps2samsung/Assets/esbuild/"{win-x64,macos-x64}

    find "$pkgdir/opt/apps2samsung" -type d -exec chmod 755 {} +
    find "$pkgdir/opt/apps2samsung" -type f -exec chmod 644 {} +
    chmod 755 "$pkgdir/opt/apps2samsung/Apps2Samsung" \
              "$pkgdir/opt/apps2samsung/Assets/esbuild/linux-x64/esbuild"

    install -Dm755 apps2samsung.sh "$pkgdir/usr/bin/apps2samsung"
    install -Dm644 apps2samsung.desktop -t "$pkgdir/usr/share/applications"
    install -Dm644 Jellyfin2Samsung-CrossOS/Assets/jelly2sams.png \
        "$pkgdir/usr/share/icons/hicolor/256x256/apps/apps2samsung.png"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
