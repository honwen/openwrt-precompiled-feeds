#
# Copyright (C) 2019-2024 honwen <https://github.com/honwen>
#
# This is free software, licensed under the GNU General Public License v3.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=zoro
PKG_UPSTREAM_VERSION:=20240828
PKG_VERSION:=0.1.0
PKG_RELEASE:=$(PKG_UPSTREAM_VERSION)
PKG_MAINTAINER:=honwen <https://github.com/honwen>

# OpenWrt ARCH: arm, i386, x86_64, mips, mipsel
# Golang ARCH: arm[5-7], 386, amd64, mips, mipsle
PKG_ARCH:=$(ARCH)
ifeq ($(ARCH),mipsel)
	PKG_ARCH:=mipsle
endif
ifeq ($(ARCH),i386)
	PKG_ARCH:=386
endif
ifeq ($(ARCH),x86_64)
	PKG_ARCH:=amd64
endif

PKG_SOURCE:=$(PKG_NAME)_linux_$(PKG_ARCH)
PKG_SOURCE_URL:=https://github.com/txthinking/$(PKG_NAME)/releases/download/v$(PKG_UPSTREAM_VERSION)/
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_UPSTREAM_VERSION)
PKG_HASH:=skip

include $(INCLUDE_DIR)/package.mk

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=Expose local server to external network
	URL:=https://github.com/txthinking/zoro
endef

define Package/$(PKG_NAME)/description
	https://github.com/txthinking/zoro
endef

define Build/Prepare
	cp -fL $(DL_DIR)/$(PKG_SOURCE) $(PKG_BUILD_DIR)/
	mv $(DL_DIR)/$(PKG_SOURCE) $(DL_DIR)/$(PKG_SOURCE)-$(PKG_UPSTREAM_VERSION)
endef

define Build/Compile
	echo "$(PKG_NAME) Compile Skiped!"
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/$(PKG_SOURCE) $(1)/usr/bin/$(PKG_NAME)
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
