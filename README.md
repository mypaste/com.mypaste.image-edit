# 图片编辑

MyPaste extension `com.mypaste.image-edit` (version `3.3.1`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「图片编辑」即可打开。

在本地裁剪、旋转、翻转、标注与马赛克，另存为新的图片条目或复制到剪贴板；原图保持不变。编辑只作用于宿主交给本次命令的那一张图片。

同一个页面也是设置窗口里的「图片编辑」菜单页（`menus[]`）：菜单页没有条目可用，页面说明编辑要从已有图片上发起。

`surface.shortcut`（⌘⇧I）声明了页面的默认快捷键。宿主 2026.1126.08 起，扩展的页面行一律是面板动作：在「设置 › 快捷键 › 面板操作」里出现「图片编辑」，为当前选中的图片打开编辑器，只在面板聚焦时生效；读者可以覆盖或恢复默认。

页面按窗口宽度分三档排布：宽窗口是工具列、画布与检查器三列；中等宽度把工具收成顶部横条；窄窗口改为单列，检查器从右侧滑出，保存、复制与关闭留在底部操作栏。

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `2af6675ab1473c9e38146ea0b6da68256a293440`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `run.sh`, `src/`, `panel.html`, or `run`: package implementation.

## Build

```bash
bun install
bun run build
```

The generated `preview.html` is intentionally ignored; edit `src/preview.html` and `src/main.ts` instead.

## 致谢

本扩展没有引入第三方代码，实现由本项目自己完成；图片的解码、编辑与导出都在本机由本项目自己完成。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
