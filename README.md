# yihua-Managementservice
Bind Guard 是一个面向已 root Android 设备的 Magisk 模块。它定时读取设备绑定号 ro.boot.bindnumber，从远程 HTTPS 地址下载黑名单，并按行做精确匹配；只有命中黑名单才执行重启，未命中、绑定号为空、列表为空、下载失败或 TLS 校验失败都不会做任何操作。

Magisk 内置 BusyBox 通常不带 TLS 支持，因此项目自带轻量的 HTTPS 下载器，使用 Mozilla CA 证书校验服务器身份，不关闭证书验证。检查间隔、启动延迟和黑名单地址均可配置。

默认检查间隔为 30-null 秒，出厂默认黑名单文件来自 gh-proxy.com 代理的 raw 文本地址。当前远程 bind.txt 为空，未加入绑定号前不会触发重启。模块支持 bindctl test（只检查、不重启）和 bindctl disable（暂停检查），且不提供远程 shell 或任意命令执行接口。
