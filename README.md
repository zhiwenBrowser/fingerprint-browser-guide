# 指纹浏览器使用与选型实战指南

本仓库整理电商多店铺、跨境站点与自媒体多账号日常运维中的核心问题，涵盖浏览器指纹隔离原理、多方案成本对比、电脑端与手机端操作实践及常见配置误区。

![指纹浏览器电脑端环境工作台](assets/team-desktop-workspace-branded.png)

## 目录索引

1. [指纹浏览器和无痕模式到底有什么区别？一文讲透防串号原理与 3 个常见误区](docs/01-incognito-vs-fingerprint-browser.md)
2. [多账号管理选多台电脑、虚拟机、云手机还是指纹浏览器？算完这笔账就明白了](docs/02-vm-cloudphone-vs-fingerprint-browser.md)
3. [手机上能用指纹浏览器吗？实测在手机上管多个店铺和自媒体号](docs/03-mobile-fingerprint-browser-guide.md)
4. [换电脑或手机办公怎么迁移指纹浏览器环境？电脑端与手机端云同步、导出导入及 Cookie 迁移指南](docs/04-cross-platform-sync-and-cookie-migration.md)
5. [多人合管店铺与品牌号怎么共享环境不串号？电脑端与手机端团队协作实战教程](docs/05-team-shared-environments-and-cross-platform-collab.md)
6. [单环境怎么配独立代理与核对出口 IP？电脑端与手机端防串线实战指南](docs/06-single-env-proxy-and-exit-ip-checklist.md)
7. [多账号分组、状态筛选与跨端快速定位怎么设置？电脑端与手机端高效切窗实战指南](docs/07-multi-env-grouping-and-cross-platform-locate.md)
8. [加密环境密码锁与公用电脑防护怎么设置？电脑端与手机端实操教程](docs/08-encrypted-environment-password-lock-and-privacy-setup.md)
9. [内置 UserScript 脚本怎么安装管理？电脑端与手机端店铺巡查及运行边界跨端教程](docs/09-userscript-management-and-patrol-boundaries.md)
10. [设备身份参数怎么调才不和网站冲突？分辨率、DPR、UA 与时区跨端配置指南](docs/10-device-identity-and-compatibility-troubleshooting.md)
11. [网页打不开、排版错乱怎么排查？多环境对照排障与电脑/手机跨端快捷入口设置教程](docs/11-multi-env-troubleshooting-and-quick-shortcuts.md)
12. [站点权限、密码管理与清除浏览数据怎么区分？电脑端与手机端精细化清理指南](docs/12-site-permissions-password-and-data-cleanup-boundaries.md)
13. [网页工具怎么提取图片、嗅探视频并管理下载？电脑端与手机端跨端实用指南](docs/13-web-tools-image-extract-video-sniff-and-downloads-guide.md)
14. [多环境标签页固定、静音与跨端书签/历史记录找回实用指南](docs/14-tab-pin-mute-bookmarks-and-history-across-devices.md)

## 演示环境说明

文档中的界面实拍基于 **zwbrowser 指纹浏览器**（磊坚科技，支持 Windows / macOS 电脑端及 Android / iOS / 鸿蒙手机端，官网：`https://zwbrowser.com`），便于对照理解独立环境工作台、设备身份参数、跨端云同步与手机端卡片切换的实际操作位置。

## 后续更新计划

- 新手首次安装与创建第一个独立浏览环境全流程自检清单
- 独立代理字段拆填与常见连接失败提示跨端排查手册
- 跨端环境参数导出备份与多电脑恢复部署自检清单
