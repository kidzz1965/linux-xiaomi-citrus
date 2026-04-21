# Reference: <https://postmarketos.org/vendorkernel>
# Kernel config based on: arch/arm64/configs/vendor/bengal-perf_defconfig

pkgname=linux-xiaomi-citrus
pkgver=4.19.325
pkgrel=0
pkgdesc="Xiaomi Poco M3 kernel fork"
arch="aarch64"
_carch="arm64"
_flavor="xiaomi-citrus"
url="https://kernel.org"
license="GPL-2.0-only"
options="!strip !check !tracedeps pmb:cross-native"
makedepends="
	bash
	bc
	bison
	devicepkg-dev
	findutils
	flex
	openssl-dev
	perl
	xz
	python3
	linux-headers
	clang
"

# Source
_repository="kernel_xiaomi_sm6115"
_commit="linux"
_tags="refs/tags/linux"
_config="config-$_flavor.$arch"
source="
	$pkgname-$_commit.tar.gz::https://github.com/kidzz1965/$_repository/archive/$_tags.tar.gz
	$_config
	selinux_include_generated_headers.patch
"
builddir="$srcdir/$_repository-$_commit"
_outdir="out"

prepare() {
	default_prepare
	. downstreamkernel_prepare
}

build() {
	unset LDFLAGS
	make O="$_outdir" ARCH="$_carch" CC="clang" HOSTCC="clang" \
		KBUILD_BUILD_VERSION="$((pkgrel + 1 ))-postmarketOS"
}

package() {
	downstreamkernel_package "$builddir" "$pkgdir" "$_carch" \
		"$_flavor" "$_outdir"

	make O="$_outdir" modules_install dtbs_install \
		ARCH="$_carch" \
		INSTALL_PATH="$pkgdir"/boot/ \
		INSTALL_MOD_PATH="$pkgdir" \
		INSTALL_MOD_STRIP=1 \
		INSTALL_DTBS_PATH="$pkgdir"/boot/dtbs
	rm -f "$pkgdir"/lib/modules/*/build "$pkgdir"/lib/modules/*/source
}

sha512sums="
86076b01667ff7b52d3fd35d01e16456107a52d711bf8f75f14cc8e171efca1d28a43f24decdd8d6fa033d8501be81979c040c54f6f9a89267c9aa36574c23e9  linux-xiaomi-citrus-linux.tar.gz
84f36498fbf77e8262c369e1c3312f50fe38d13da2a7c245ff23eb22cd587d63cc379330bd782badfc135e40823be4180cc1ee2513cfe7979315b34faadf439a  config-xiaomi-citrus.aarch64
e44845f48583be3892e32b4ada2e70ed170eeaeb0def50747ce27a8e4b6851b827138800068fa745126af890398478201253aedb5fd93df6b85625bf3bcc9581  selinux_include_generated_headers.patch
"
