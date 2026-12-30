#
# Quickfile - 轻量高性能 Web 文件管理器（Rust/Axum）
# 适配本仓库主线自带的 include/rust-package.mk（feeds 中已无 lang/rust）
#

include $(TOPDIR)/rules.mk

# 本 base 的 Kconfig 没有 USE_RUST_TOOLCHAIN 选项，make 层必须显式置位，
# 否则 rust-values.mk 会要求 feeds 里已不存在的 rust/host
CONFIG_USE_RUST_TOOLCHAIN:=y

PKG_NAME:=quickfile
PKG_VERSION:=2.0.9
PKG_RELEASE:=1

PKG_SOURCE:=quickfile-src-$(PKG_VERSION).tar.xz
PKG_SOURCE_URL:=https://r2.cooluc.com/source
PKG_HASH:=f73204997e3a572f05e303be1cfb7bb82a03bd3a2a5052a9b9d3217a00233f3b
PKG_BUILD_DIR:=$(BUILD_DIR)/quickfile-src-$(PKG_VERSION)

PKG_MAINTAINER:=sbwml <admin@cooluc.com>
PKG_LICENSE:=Apache-2.0
PKG_LICENSE_FILES:=LICENSE

PKG_BUILD_PARALLEL:=1

include $(INCLUDE_DIR)/package.mk
include $(TOPDIR)/include/rust-package.mk

# 上游源码包未内置 crates vendor 目录，允许 cargo 在构建时在线拉取依赖（CI 具备外网）
RUST_PKG_LOCKED:=0
CARGO_PKG_ARGS:=
# 不再声明 rust/host：本仓库 Rust 走 tools/rust + include/rust-package.mk（依赖由 RUST_PKG_BUILD_DEPENDS 自动补 libstd-rust）

define Package/quickfile
	SECTION:=net
	CATEGORY:=Network
	SUBMENU:=Web Servers/Proxies
	TITLE:=Quick File Manager
	DEPENDS:=$(RUST_ARCH_DEPENDS) +liblzma +libstd-rust
	URL:=https://git.cooluc.com/sbwml/quickfile
endef

define Package/quickfile/description
  A high-performance, lightweight web file manager built with Rust (Axum) and Vue 3,
  featuring an integrated terminal and multimedia preview, tailored for embedded
  systems and the OpenWrt ecosystem.
endef

define Package/quickfile/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_INSTALL_DIR)/bin/quickfile $(1)/usr/bin/

	$(INSTALL_DIR) $(1)/etc/init.d
	$(INSTALL_BIN) $(CURDIR)/files/quickfile.init $(1)/etc/init.d/quickfile
endef

$(eval $(call RustBinPackage,quickfile))
$(eval $(call BuildPackage,quickfile))
