# dshx-mobile

DSHX 独立发布的移动端 Web UI 适配插件（MIT）。替代旧的内置 `dsh-web-mobile`，不包含服务端路由、压缩或后台接口，保持轻量。

## 功能

- **Material 3 移动壳**：实色侧栏抽屉、标准 scrim 遮罩、圆角描边输入卡与全屏右侧文件/预览面板。
- **软键盘适配**：通过 `visualViewport` 同步可视高度并锁定页面滚动，避免输入框被顶飞；键盘区域过窄时自动隐藏次要输入行。
- **移动操作逻辑**：左缘右滑打开抽屉、抽屉内左滑关闭；切换/新建会话后抽屉自动收起；Esc 关闭抽屉；打开抽屉前自动收起软键盘。
- **触屏回车换行**：接入 Lexical `KEY_ENTER_COMMAND`，普通回车插入换行，发送使用界面按钮。
- **附件入口**：通过 `conversation.input.left` 槽位注册附件按钮，触发宿主 file input。
- **性能**：所有触摸/窗口监听为 passive；`MutationObserver` 只等待 AppFrame 出现，找到后立即断开；无定时轮询。
- **防止缩放**：输入框使用 16px 字号，窄屏触屏重新排版。
- **Material 3 细化样式**：跟随宿主 Web UI 的主色变量，为抽屉、输入卡片、头部与右侧面板注入统一的实色表面、1dp 描边和 24dp 圆角。

## 安装

适合支持 DSH `dsh.client` 双端插件的环境（DSHX 0.3.0-rc.4 / 0.3.5 已验证打包）：

1. 将本目录放入 DSH Web profile 可解析的插件位置，或在宿主插件管理器中安装目录；
2. 确保 profile 的 `bundles` 与 `dependencies` 包含 `dshx-mobile`；
3. `cordis.patch.yml` 会插入 `dshx-mobile` 插件行，`package.json` 声明 `./client` 客户端入口；
4. 重启 DSH Web / DSHX 后生效。

在 DSHX 中该插件随 APK 作为内置签名插件分发；本仓库是独立发布版本，方便单独更新与反馈。

## 目录

```
package.json
cordis.patch.yml
lib/index.js      Host 半部：仅保留 Cordis 行
lib/client.js     浏览器半部：玻璃样式、手势、键盘与附件
```

## 许可

MIT。作者：aaa67。
