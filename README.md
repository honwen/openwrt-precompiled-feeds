Some Precompiled Tools for OpenWrt
===

版本维护
---

APK 和 opkg 共用同一套版本字段。下载链接和文件名使用 `PKG_UPSTREAM_VERSION`，
保留上游版本中的连字符。URL 模板负责添加上游要求的 `v` 前缀。
带 `@提交号` 的文件使用 `PKG_SOURCE_VERSION`，日期前缀使用 `PKG_SOURCE_DATE`。

Makefile 将上游版本转换为 `PKG_VERSION`，例如 `2.12.0-2` 转为 `2.12.0.2`。
`PKG_RELEASE` 展开后为非负整数。`./update.sh` 检查更新，`./update.sh --update`
写入上游字段并同步日期。更新带提交号的包时，脚本会核对新标签对应的下载文件。

`tcping` 已切回 [cloverstd/tcping](https://github.com/cloverstd/tcping)。
包版本使用日期前缀，确保从 fork 的 `0.2.3` 切换到上游 `0.2.0` 时仍可正常升级。

旧版 opkg 会把 `gost-plugin` 和 `pingtunnel` 的新版本号判为较旧。
已安装这些旧包的设备需要在首次迁移时手动替换相应包。新刷固件不受影响。

编译
---

 - 从 OpenWrt 的 [SDK][S] 编译

   ```bash
   # 以 ar71xx 平台为例
   tar xJf openwrt-sdk-18.06.1-ar71xx-tiny_gcc-7.3.0_musl.Linux-x86_64.tar.xz
   cd openwrt-sdk-*-ar71xx-*
   # 获取 precompiled-feeds Makefile
   git clone https://github.com/honwen/openwrt-precompiled-feeds.git package/precompiled
   # 选择要编译的包
   make menuconfig
   # 开始编译
   make package/precompiled/compile V=99
   ```


  [S]: https://openwrt.org/docs/guide-developer/using_the_sdk#obtain_the_sdk
