#
# Copyright (C) 2023-2026 honwen <https://github.com/honwen>
#
# This is free software, licensed under the GNU General Public License v3.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=udphop
PKG_UPSTREAM_VERSION:=1.1.8
PKG_VERSION:=$(subst -,.,$(PKG_UPSTREAM_VERSION))
PKG_RELEASE:=20261022
PKG_MAINTAINER:=honwen <https://github.com/honwen>

PKG_ARCH:=$(ARCH)
ifeq ($(ARCH),x86_64)
	PKG_ARCH:=x64
endif
ifeq ($(ARCH),aarch64)
	PKG_ARCH:=arm64
endif

PKG_SOURCE:=$(PKG_NAME)-linux-musl-$(PKG_ARCH).tar.bz2
PKG_SOURCE_URL:=https://github.com/cnbatch/udphop/releases/download/v$(PKG_UPSTREAM_VERSION)/
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_UPSTREAM_VERSION)-$(ARCH)
PKG_HASH:=skip

include $(INCLUDE_DIR)/package.mk

define Build/Prepare
	tar -C $(PKG_BUILD_DIR)/ -jxf $(DL_DIR)/$(PKG_SOURCE)
endef

define Build/Compile
	echo "$(PKG_NAME) Compile Skiped!"
endef

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=A tool of TCP/UDP's Port Hopping
	URL:=https://github.com/cnbatch/udphop
endef

define Package/$(PKG_NAME)/description
	https://github.com/cnbatch/udphop
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/udphop $(1)/usr/bin/
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
