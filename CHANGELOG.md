## 0.2.0

- GitHub 仓库更名为 `dsh-plugin-dshx-mobile`，README 明确标注为 DSH Cordis 插件。
- 样式改为细化的 Material 3：实色表面、描边、24dp 圆角，去掉玻璃模糊。
- 保留并优化侧缘滑动开合、打开前收键盘、MutationObserver 断开、passive 监听、回车换行与附件按钮。

## 0.1.0

- 初始独立发布：DSHX 自写移动端 Web UI 适配。
- 圆角玻璃抽屉、右侧面板全屏、输入区玻璃与键盘可视高度处理。
- 触屏回车换行、抽屉自动关闭、附件按钮。
- 左缘右滑打开 / 抽屉内左滑关闭，打开前收键盘。
- 优化性能：MutationObserver 找到 AppFrame 后断开，passive 触摸/视口监听，无轮询。
