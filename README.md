# BLTH Liquid Glass Demo

用 [liquid-glass-react](https://github.com/rdev/liquid-glass-react)（MIT，Apple Liquid Glass 复刻组件）做的界面演示。

- 包名 `com.blth.danmaku.demo`（和正式模块 `com.blth.newdanmach` 不同，可共存）
- 技术：React 19 + 组件内置 SVG `feDisplacementMap` 位移图 + `backdrop-filter`
- 只改界面，不含任何注入、发送、Cookie 读取，按钮点了只会打印本地假日志
- 构建：`npx esbuild src/app.jsx --bundle --minify --format=iife --outfile=assets/app.js`
