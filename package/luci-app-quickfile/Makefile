# Quickfile LuCI 模块（依赖已改为独立监听版 quickfile，不再强制 luci-nginx）
include $(TOPDIR)/rules.mk

# luci.mk 用 PKG_NAME?=$(LUCI_NAME)=$(notdir ${CURDIR})，但本包位于 package/<dir> 一级目录时
# 扫描阶段的 CURDIR 会取到顶层目录，name 变成仓库目录名，导致 PACKAGE_luci-app-quickfile
# 这个 Kconfig 符号根本不存在（配置里写 =y 也无效果，defconfig 后 LuCI 界面没有）
# 参照 package/luci-app-honk 显式指定 PKG_NAME。
PKG_NAME:=luci-app-quickfile
LUCI_NAME:=luci-app-quickfile

LUCI_TITLE:=LuCI File Manager module
LUCI_DEPENDS:=+quickfile
LUCI_PKGARCH:=all

PKG_LICENSE:=Apache-2.0
PKG_VERSION:=1.0.0
PKG_RELEASE:=1
PKG_MAINTAINER:=sbwml <admin@cooluc.com>

include $(TOPDIR)/feeds/luci/luci.mk
