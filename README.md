# 廖姐圣诞快乐 🌲

一个**单文件**的 3D 粒子圣诞树网页：螺旋灯带、地面光环、空中星点、树顶爱心、前景雪花，自动旋转。

原版是 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree)（Python + Pygame），这里用原生 Canvas 2D 重写，**零依赖、断网可用**。

## 在线看

👉 **https://xol-jj.github.io/christmas-tree/**

手机上直接打开链接即可，不用安装任何东西。

## 本地看

下载 `index.html` 双击打开，或用任意静态服务器托管。

## 实现要点

- 点云分布沿用原版 `tree.py`，每个粒子带随机亮度：多数是暗尘，少数是亮闪
- 深度分桶 + 画家算法逐像素绘制，保证前后遮挡正确
- 辉光：画面降采样到 1/8 → 模糊 → 滤色叠加
- 低端设备自动降分辨率保帧率；竖屏手机自动切换居中排版
