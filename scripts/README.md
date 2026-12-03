# scripts/ —— 工具脚本登记表

> 唯一登记处：**新增/改名/删除脚本时同步改这张表**（一行一个），否则 `proj-audit` 会报
> `tool-undocumented`。每个脚本头部三行契约：作用 / 用法 / 退出码（或"由谁调用、不单独跑"）。
> 以下「需要」列写清前置：本地窗口、CDP、网络、PowerShell、Python 依赖。

## A. 版本与发布（`npm run version:set`、CI 发布流程）

| 脚本 | 作用 | 用法 / 由谁调用 |
|---|---|---|
| `set-version.mjs` | **版本号唯一入口**，同步六个版本文件 | `npm run version:set -- <X.Y.Z>` |
| `release-version.mjs` | 版本号解析/递增纯函数（Android versionCode 规则、beta 段） | 被其它脚本 import |
| `release-tags.mjs` | 读远端 Release tag（`gh api --paginate`，避免超大 body 撑爆 buffer） | 被发布脚本 import |
| `create-beta-tag.mjs` | 为指定完整 SHA 建测试版带注释 tag（拒绝非法版本/非完整 SHA/覆盖已有 tag） | 被 `prepare-beta-release.mjs` 调用 |
| `prepare-beta-release.mjs` | 从远端 tag 推算下一个测试版号、校验 SHA、写 GitHub Actions 输出 | CI 内 `node scripts/prepare-beta-release.mjs` |
| `collect-beta-assets.mjs` | 按 `BETA_VERSION` 收集发布资产 + sha256 清单 | `BETA_VERSION=<ver> node scripts/collect-beta-assets.mjs` |
| `beta-release-summary.mjs` | 把测试版更新日志归档进对应 Release 正文 | 被发布流程/`test-beta-release.mjs` 调用 |
| `prune-beta-releases.mjs` | 只删旧测试版 Release（tag 保留作编号历史） | `node scripts/prune-beta-releases.mjs` |

## B. 构建与打包

| 脚本 | 作用 | 用法 / 需要 |
|---|---|---|
| `android-build.mjs` | 生成 Android 工程资源（图标/清单）并驱动构建 | `node scripts/android-build.mjs`；需要 Android SDK/JDK |
| `gen-msix-assets.ps1` | 从 256×256 图标生成 MSIX 各尺寸磁贴 | PowerShell；`-Source`/`-OutDir` 可覆盖 |
| `prepare-windows-portable.ps1` | 打 Windows 便携版（x64/arm64） | `.ps1 -Architecture x64`；需要 Rust target |
| `generate-nsis-images.py` | 生成 NSIS 安装器侧栏/头图 | `python3 scripts/generate-nsis-images.py`；需要 Pillow |
| `fix-appimage-permissions.sh` | 修正 AppImage 打包后的可执行位 | `sh scripts/fix-appimage-permissions.sh` |
| `clean-dist.mjs` | 清理 `dist/` | `node scripts/clean-dist.mjs` |
| `docker-web-entrypoint.sh` | Web 版容器入口（端口归一、挂载目录属主修正） | 容器内自动执行 |

## C. 资料更新

| 脚本 | 作用 | 用法 / 需要 |
|---|---|---|
| `update-device-catalog.mjs` | 刷新设备目录数据 | `node scripts/update-device-catalog.mjs`；需要网络 |
| `update-apple-device-catalog.mjs` | 刷新 Apple 设备目录 | 同上 |
| `dev-live-tile.ps1` | 开发用：开关 Windows 10 动态磁贴（**不是**用户启用方式） | PowerShell |

## D. 测试

### D1. 纯逻辑 / 组件级（`node --test`）

| 脚本 | 作用 |
|---|---|
| `test-beta-release.mjs` | 测试版发布链回归（版本分配/tag/资产/日志归档） |
| `heic-worker-plugin.test.mjs` | HEIC 解码线程抽取插件单测 |
| `icon-svg-plugin.test.mjs` | 内置 SVG 图标不依赖字体资源 |
| `test-desktop-update.sh` | 桌面更新助手的进程/清理行为 |
| `test-light-background.mjs` | 浅色背景渲染回归 |
| `test-captcha-csp.mjs` / `test-captcha-sdk-csp.mjs` | 易盾滑块在 CSP 下的加载回归 |
| `test-image-save-csp.mjs` | 图片保存路径的 CSP 回归 |
| `test-detail-actions-layout.mjs` / `test-downloads-layout.mjs` / `test-message-composer-layout.mjs` / `test-mobile-reading-layout.mjs` / `test-no-image-detail-layout.mjs` / `test-settings-layout.mjs` | Vue SFC 布局断言（编译模板+样式后在真浏览器里量） |

### D2. 真窗口回归（Tauri WebView + CDP，**需要先起开发程序**）

| 脚本 | 作用 |
|---|---|
| `test-feed-navigation-cdp.mjs` | 信息流导航（含返回栈） |
| `test-home-regressions-cdp.mjs` | 首页历史回归合集 |
| `test-comment-escape-cdp.mjs` | 连续 Esc 不再把话题列表跳回旧帖 |
| `test-comment-metadata-cdp.mjs` | 评论元信息展示 |
| `test-notification-comments-cdp.mjs` | 通知里的评论跳转 |
| `test-memory-cdp.mjs` | 页面淘汰可回收 + 缓存返回恢复滚动位置 |
| `test-resource-cache-cdp.mjs` | 资源缓存命中与失效 |

端口用 `CDP_PORT`（默认 9222/9226）、页面用 `CDP_PAGE_URL` 覆盖。

## E. Vite 插件（构建期，不单独跑）

| 脚本 | 作用 |
|---|---|
| `heic-worker-plugin.ts` | 把供应商内嵌的解码线程保留为独立资源，避免主线程解析整段线程源码 |
| `icon-svg-plugin.ts` | 把图标编译成内置 SVG（不依赖字体资源） |
| `web-emoji-assets-plugin.ts` | Web 版 emoji 资源注入 |
