小米笔记导出助手 (XiaomiNoteArchive)
Xiaomi Note Archive Exporter小米笔记存档导出器Xiaomi Note Archive Exporter
一套将小米笔记（com.miui.notes）备份还原为高保真图文网页的桌面应用。
不依赖小米官方恢复环境，直接从备份解析私有数据，迁移为可离线浏览、
可长期保存的 HTML 笔记册。
📖 核心特性与技术架构 (Architecture & Features)?? Core Characteristics and Technical Architecture (Architecture & Features)?? Core Characteristics and Technical Architecture (Architecture & Features)
相比官方导出图文错位、排版丢失的局限，本助手专注于保留原文排版、
保护隐私与保证资产完整。
备份深度解析与资产还原 (Backup Deep Parsing & Asset Recovery)备份深度解析与资产还原 (Backup Deep Parsing & Asset Recovery)备份深度解析与资产还原 (Backup Deep Parsing & Asset Recovery)
针对小米笔记备份包，在应用层还原图文结构，并通过 SHA256 建立资产索引：
从备份恢复全部图片资产，落盘至 assets 目录；
生成 manifest.json 资产清单，逐图记录 sha256 与校验状态（verified）；
asset_recovery_checkpoint.json 记录恢复进度，支持断点续传，The "asset_recovery_checkpoint.json" file records the recovery progress and supports resuming from a paused point.The "asset_recovery_checkpoint.json" file records the recovery progress and supports resuming from a paused point.
已存在的文件会被复用、不重复下载。
隐私脱敏引擎 (Privacy Scrubbing Engine)Privacy Scrubbing EnginePrivacy Scrubbing Engine
用于下载鉴权的 Cookie  Token 仅存于内存会话、运行时刷新，绝不写入导出
文件或日志；导出清单 security 字段明确标注不输出 Cookie、Token、原始
文件 ID 与外部资源依赖。生成的网页不含账号凭据，可直接分享。
图文 HTML 渲染引擎 (HTML Render Engine)图文 HTML 渲染引擎图文 HTML 渲染引擎
将笔记还原为带排版的图文网页：
保留文字、图片、标题层级与对齐方式；
长截图  聊天记录以手机宽度（640px）原始比例呈现，超出部分滚轮滚动浏览；
内置浅色  深色双主题，高保真交互体验。
完整性校验与离线归档 (Integrity Verification & Offline Archive)Integrity Verification & Offline ArchiveIntegrity Verification & Offline Archive
每册导出 note.html（图文网页）+ note.json（结构化记录）+Each volume exports note.html (graphic and text web page) + note.json (structured record) +
manifest.json（资产清单）+ assets（图片）；校验流程比对磁盘文件与
清单中的 sha256，不一致即报错，确保资产零缺失、零篡改。
📂 快速开始指南 (Quick Start)   ?? 快速入门指南 (Quick Start)   ?? 快速入门指南 (Quick Start)
获取软件
从发布页下载 XiaomiNoteArchive 便携包（.zip）。
运行环境
Windows 桌面应用（PySide6  Qt6），内置 Chromium 运行时，免安装、解压即用。
一键导出
解压便携 zip；
进入 XiaomiNoteArchive 文件夹，双击 XiaomiNoteArchive.exe；Enter the XiaomiNoteArchive folder and double-click XiaomiNoteArchive.exe;Enter the XiaomiNoteArchive folder and double-click XiaomiNoteArchive.exe;
导入小米笔记备份，选择导出，即可生成图文 HTML 笔记册。
