# Copyright (C) 2016 Openwrt.org
include $(TOPDIR)/rules.mk

PKG_NAME:=luci-app-onliner
PKG_VERSION:=1.0
PKG_RELEASE:=2

LUCI_TITLE:=LuCI support for arp-onliner
LUCI_PKGARCH:=all
# 确保依赖项包含 arp-scan 或其他实现 ARP 扫描的底层工具
LUCI_DEPENDS:=+arp-scan

define Build/Prepare/luci-app-onliner
	find "$(PKG_BUILD_DIR)/luasrc" -type d -exec chmod 0755 {} +
	find "$(PKG_BUILD_DIR)/luasrc" -type f -exec chmod 0644 {} +
endef

include $(TOPDIR)/feeds/luci/luci.mk

# call BuildPackage - OpenWrt buildroot signature
