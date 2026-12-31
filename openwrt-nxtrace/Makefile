#
# Copyright (C) 2023-2026 honwen <https://github.com/honwen>
#
# This is free software, licensed under the GNU General Public License v3.
# See /LICENSE for more information.
#

include $(TOPDIR)/rules.mk

PKG_NAME:=nxtrace
PKG_UPSTREAM_VERSION:=1.7.7
PKG_VERSION:=$(subst -,.,$(PKG_UPSTREAM_VERSION))
PKG_RELEASE:=20261212
PKG_MAINTAINER:=honwen <https://github.com/honwen>

# OpenWrt ARCH: arm, aarch64, i386, x86_64, mips, mipsel
# Golang ARCH: arm[5-7], arm64, 386, amd64, mips, mipsle
PKG_ARCH:=$(ARCH)
ifeq ($(ARCH),mips)
	PKG_ARCH:=mips_softfolat
endif
ifeq ($(ARCH),mipsel)
	PKG_ARCH:=mipsle_softfolat
endif
ifeq ($(ARCH),arm)
	PKG_ARCH:=armv6
	ifneq ($(BOARD),bcm53xx)
		PKG_ARCH:=armv7
	endif
endif
ifeq ($(ARCH),aarch64)
	PKG_ARCH:=arm64
endif
ifeq ($(ARCH),i386)
	PKG_ARCH:=386
endif
ifeq ($(ARCH),x86_64)
	PKG_ARCH:=amd64
endif

PKG_SOURCE:=nexttrace_linux_$(PKG_ARCH)
PKG_SOURCE_URL:=https://github.com/nxtrace/NTrace-core/releases/download/v$(PKG_UPSTREAM_VERSION)/
PKG_BUILD_DIR:=$(BUILD_DIR)/$(PKG_NAME)-$(PKG_ARCH)-$(PKG_UPSTREAM_VERSION)
PKG_HASH:=skip

include $(INCLUDE_DIR)/package.mk

define Build/Prepare
	cp -Lf "$(DL_DIR)/$(PKG_SOURCE)" $(PKG_BUILD_DIR)/$(PKG_NAME)
	chmod a+x $(PKG_BUILD_DIR)/$(PKG_NAME)
endef

define Build/Compile
	echo "$(PKG_NAME)Compile Skipped!"
endef

define Package/$(PKG_NAME)/postinst
#!/bin/sh
if [ -z "$${IPKG_INSTROOT}" ]; then
	if [ -f /etc/uci-defaults/$(PKG_NAME) ]; then
		( . /etc/uci-defaults/$(PKG_NAME) ) && \
		rm -f /etc/uci-defaults/$(PKG_NAME)
	fi
fi
exit 0
endef

define Package/$(PKG_NAME)
	SECTION:=net
	CATEGORY:=Network
	TITLE:=NextTrace, an open source visual route tracking CLI tool
	URL:=https://github.com/nxtrace/NTrace-core
endef

define Package/$(PKG_NAME)/description
	https://github.com/nxtrace/NTrace-core
endef

define Package/$(PKG_NAME)/install
	$(INSTALL_DIR) $(1)/usr/bin
	$(INSTALL_BIN) $(PKG_BUILD_DIR)/$(PKG_NAME) $(1)/usr/bin/
	$(INSTALL_DIR) $(1)/etc/uci-defaults
	$(INSTALL_BIN) ./files/uci-defaults $(1)/etc/uci-defaults/$(PKG_NAME)
endef

$(eval $(call BuildPackage,$(PKG_NAME)))
