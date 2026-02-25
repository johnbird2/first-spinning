# 🎰 炫酷抽奖 · 欧气满满

基于 Vue 3 + Vite 的转盘抽奖小应用，霓虹赛博风，转盘 + 彩带 + 弹窗一气呵成。

## 功能

- **转盘抽奖**：点击「立即抽奖」随机中奖，转盘缓动停到对应奖项
- **霓虹风格**：深色背景、渐变光球、网格与粒子动效
- **中奖彩带**：开奖瞬间全屏彩带动画
- **结果弹窗**：展示中奖内容，支持「再抽一次」

## 技术栈

- Vue 3（Composition API）
- Vite 5
- 纯 CSS 动画（无额外 UI 库）

## 快速开始

```bash
# 安装依赖
npm install

# 启动开发服务器
npm run dev
```

浏览器访问终端里提示的地址（一般为 http://localhost:5173）即可体验。

## 构建与预览

```bash
npm run build   # 打包
npm run preview # 本地预览打包结果
```

## 自定义奖项

在 `src/App.vue` 中修改 `prizes` 数组即可调整奖项与颜色：

```js
const prizes = [
  { label: '谢谢参与', color: '#4a5568' },
  { label: '红包 8.8 元', color: '#e53e3e' },
  // ...
]
```

祝你好运 🍀
