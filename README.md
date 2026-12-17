# AdGuardHomeForRoot-inotifyd

[原项目地址](https://github.com/twoone-3/AdGuardHomeForRoot) 


[English](README_en.md) | 简体中文

- version 与 AdGuardHome版本 同步
- versionCode 与 schema_version 同步
- author 为 更新日期

## 手动更新方法
1. 修改：
- version.json
- changelog.md
- /src/module.prop
2. Releases-Draft a new release
3. 只创建tag即可，tag 必须为 8 位日期（YYYYMMDD）

## 快速开始

1. 前往 [Release](https://github.com/asdf324lakj/AdGuardHomeForRoot-inotifyd/releases/latest) 页面下载模块
2. 检查 Android 设置 -> 网络和互联网 -> 高级 -> 私人 DNS，确保 `私人 DNS` 关闭
3. 在 root 管理器中安装模块，重启设备
4. 若看到模块运行成功的提示，则可以访问 <http://127.0.0.1:3000> 进入 AdGuardHome 后台，默认用户密码 root/root
5. 若需高级使用教程和常见问题解答，请访问 **[文档与教程](docs/index.md)**。
tag 必须为 8 位日期（YYYYMMDD）
