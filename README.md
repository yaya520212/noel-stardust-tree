# NOËL · 星尘圣诞

> 3D 粒子体感交互圣诞树 —— 基于 **Three.js** 与 **MediaPipe Hands** 构建的实时星尘圣诞树实验。

**🔗 在线体验 / Live Demo**: https://yaya520212.github.io/noel-stardust-tree/

---

## ✨ 作品亮点

- **双形态无缝切换**：支持在 **「树 · TREE」** 与 **「银河 · GALAXY」** 两种粒子空间形态之间丝滑变形。
- **四大主题配色**：内置 **黑金香槟**、**极光冰晶**、**祖母绿钨丝**、**霜银月光** 四套氛围色板，一键切换全场光影。
- **MediaPipe 体感手势交互**：在 HTTPS 环境（如 GitHub Pages）下开启摄像头权限，即可通过手势实时操控圣诞树的聚散、旋转与粒子张力。
- **审美精修面板**：支持实时调节 `Bloom` 辉光强度/阈值/半径、爆炸扩散半径、湍流频率、旋转速度、粒子尺寸、地面光晕与扫光速度。
- **照片铸入星语卡**：支持将本地照片拖入页面，铸造成环绕星尘圣诞树的专属星语卡片。

## 🛠️ 技术栈

- **3D 渲染与后期辉光**：Three.js (`0.170.0`) + UnrealBloomPass
- **手势识别**：MediaPipe Tasks Vision (`@mediapipe/tasks-vision@0.10.14`)
- **部署形式**：单文件 [`index.html`](index.html)，开箱即用，零构建步骤

## 🚀 本地运行

由于浏览器摄像头权限策略（`getUserMedia` 需要安全上下文），建议通过本地静态服务器运行，或直接访问上方的 **GitHub Pages** 在线地址：

```bash
npx serve .
# 或
python3 -m http.server 8080
```
