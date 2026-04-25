# Reference: <https://postmarketos.org/vendorkernel>
# Kernel config based on: arch/arm64/configs/(CHANGEME!)

maintainer=""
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
	flex
	findutils
	perl
	python3
	xz
	build-base
	linux-headers
	clang
	llvm
	lld
	openssl-dev
	elfutils-dev
	ncurses-dev
	binutils
"

# Source
_repository="kernel_xiaomi_citrus_sm6115"
_commit="f6367f57f9efbb4926f83d64b176510c3f8832af"
_config="config-$_flavor.$arch"
source="
	$pkgname-$_commit.tar.gz::https://github.com/greenforce-project/$_repository/archive/$_commit.tar.gz
	$_config
"
builddir="$srcdir/$_repository-$_commit"
_outdir="out"

prepare() {
	default_prepare
	. downstreamkernel_prepare
}

build() {
	unset LDFLAGS
	make O="$_outdir" LLVM=1 LLVM_IAS=1 ARCH="$_carch" CC="clang" HOSTCC="clang" \
		KBUILD_BUILD_VERSION="$((pkgrel + 1 ))-postmarketOS"
}
package() {
	downstreamkernel_package "$builddir" "$pkgdir" "$_carch" \
		"$_flavor" "$_outdir"
	make O="$_outdir" LLVM=1 LLVM_IAS=1 modules_install dtbs_install \
		ARCH="$_carch" \
		INSTALL_PATH="$pkgdir"/boot/ \
		INSTALL_MOD_PATH="$pkgdir" \
		INSTALL_MOD_STRIP=1 \
		INSTALL_DTBS_PATH="$pkgdir"/boot/dtbs
	rm -f "$pkgdir"/lib/modules/*/build "$pkgdir"/lib/modules/*/source
}

sha512sums="
a700335c25341b9f607fc8c21a6fa9b11648944b515a62a4186036311daf444206fc330529eb825d468ffc1aedb49e88e9a77c6bf6c67f5e096444ec4f31c0fa  linux-xiaomi-citrus-f6367f57f9efbb4926f83d64b176510c3f8832af.tar.gz
944158903c2eac06b73c65f963b18c0d44ea9aa15fb0b81754fef2f81afe1209b6681e428a06b311adb21c8fedd3c6c85250dbdd139a4ebc905be3182a1c537b  config-xiaomi-citrus.aarch64
"
