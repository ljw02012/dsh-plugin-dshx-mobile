# dsh-plugin-dshx-mobile

**DSH（DeepSeek Harness）Cordis 插件 · 移动端 Web UI 适配 · Material 3**  
Plugin package id: `dshx-mobile` · Author: [aaa67](https://github.com/ljw02012) · License: MIT

这是一个可直接用于 DSH / DSHX 的独立插件仓库，为 DSH Web UI 提供手机端适配：Material 3 抽屉与输入卡、软键盘避让、触屏回车换行、侧缘手势和附件入口。DSHX 内置的同名插件就是本仓库版本。

## 插件身份（一眼确认它是 DSH 插件）

| 字段 | 值 |
|---|---|
| GitHub 仓库 | `ljw02012/dsh-plugin-dshx-mobile` |
| DSH 插件包名 | `dshx-mobile` |
| 插件类型 | Cordis dual-face plugin（Host + Web Client） |
| Host 入口 | `lib/index.js`（`export const name = 'dshx-mobile'` / `export function apply()`） |
| Client 入口 | `lib/client.js`（`window.__ModuleLoader__.load({ id: "dshx-mobile", ... })`） |
| Cordis patch | `cordis.patch.yml`（插入 `dshx-mobile` 行） |
| `dsh.bundle.patch` | `./cordis.patch.yml` |
| `dsh.client.platform` | `web` |
| 已验证宿主 | DSH 0.3.0-rc.4 / DSHX 0.3.5–0.3.6 |

## 功能

- **Material 3 移动壳**：实色 tonal 抽屉、标准 scrim 遮罩、24dp 圆角描边输入卡与全屏右侧文件/预览面板。
- **软键盘适配**：通过 `visualViewport` 同步可视高度并锁定页面滚动，避免输入框被顶飞；键盘区域过窄时自动隐藏次要输入行。
- **移动操作逻辑**：左缘右滑打开抽屉、抽屉内左滑关闭；切换/新建会话后抽屉自动收起；Esc 关闭抽屉；打开抽屉前自动收起软键盘。
- **触屏回车换行**：接入 Lexical `KEY_ENTER_COMMAND`，普通回车插入换行，发送使用界面按钮。
- **附件入口**：通过 `conversation.input.left` 槽位注册附件按钮，触发宿主 file input。
- **性能**：触摸/窗口/视口监听均为 passive；`MutationObserver` 只等待 AppFrame 出现，找到后立即断开；无定时轮询。
- **防止缩放**：输入框使用 16px 字号，窄屏触屏重新排版。

## 安装到 DSH / DSHX

适用支持 DSH `dsh.client` 双端插件的环境（DSH 0.3.0-rc.4 / DSHX 0.3.6 已验证打包）：

1. 将本仓库放入 DSH Web profile 可解析的位置，或者在宿主插件管理器中安装本目录；
2. 确保 profile 的 `dsh.profile.bundles` 与 `dependencies` 包含 `dshx-mobile`，依赖指向本目录；
3. `cordis.patch.yml` 会插入 `dshx-mobile` 插件行，`package.json` 同时声明 Host 入口与 `./client` 客户端入口；
4. 重启 DSH Web / DSHX 后生效。

也可以按传统 Cordis 插件方式，把本仓库作为本地 bundle 放进 DSH profile 的 `node_modules/dshx-mobile` 并加入 `bundles`。在 DSHX 中该插件随 APK 作为内置签名插件分发；本仓库用于独立更新、分发与 issue 反馈。

## 目录

```
package.json          DSH 插件包声明（dsh.bundle.patch / dsh.client）
cordis.patch.yml      Cordis 插件行：insert id/name = dshx-mobile
lib/index.js          Host 半部：仅保留 Cordis 插件行
lib/client.js         Web Client 半部：Material 3 样式、手势、键盘、回车与附件
LICENSE               MIT
```

## 反馈

- Issues: https://github.com/ljw02012/dsh-plugin-dshx-mobile/issues
- Releases: https://github.com/ljw02012/dsh-plugin-dshx-mobile/releases

## 许可

MIT © 2026 aaa67
