# 圣诞树 · 网页版（廖姐圣诞快乐）

把 [ZekangLi-Zico/Christmas-Tree](https://github.com/ZekangLi-Zico/Christmas-Tree)（Python + Pygame 的 3D 旋转圣诞树）
改写成**单文件网页**：螺旋灯带与填充粒子、地面光环、空中星点、树顶 3D 爱心、前景大雪花、自动旋转，
全部用原生 Canvas 2D 还原，零依赖、不联网也能跑。

页面上只显示一行：

> Merry Christmas

（Monotype Corsiva 手写体，和原版 `tree.py` 用的是同一款字体）

原脚本里的 "Merry Christmas" 和 "647" 已全部去掉。

## 在线看

👉 https://xol-jj.github.io/christmas-tree/

## 打开方式

双击 `index.html`（Chrome / Edge 最佳，手机也能直接打开）。

## 部署到网上

把 `index.html` 传上去即可得到可分享的网址：

- **GitHub Pages**：新建仓库 → 上传 `index.html` → Settings → Pages → main 分支根目录。
- **Netlify Drop**：文件夹拖到 <https://app.netlify.com/drop>。
- **Vercel**：网页端导入仓库，或 `vercel --prod`。
- **局域网**：`python -m http.server 8000`，同 Wi-Fi 下手机访问电脑 IP。

## 观感参数（都在 index.html 里）

| 想改什么 | 位置 |
| --- | --- |
| 祝福语 | `.greeting` 下的两个 `<p>` |
| 字体 | `.greeting` 的 `font-family`（默认 华文行楷 STXingkai） |
| 字号 / 位置 | `.l1` `.l2` `.greeting` |
| 机位 | `CAM_DIST` `CAM_HEIGHT` `PITCH` |
| 粒子数量 | `TREE_POINTS` `GROUND_POINTS` `STAR_POINTS` `HEART_POINTS` |
| 辉光强弱 | `BLOOM_GAIN`（强度）`BLOOM_ALPHA`（叠加比例）`BLOOM_SCALE`（光晕半径） |
| 整体色调 | `#scene` 的 `filter: blur() saturate() brightness()` |

## 启动画面

打开先看到一屏「星空 + 雪山 + 光海」：

- 程序生成的 240 颗星，天顶一颗亮星
- 两层雪山剪影压在地平线上
- 地面是一整片向远处铺开的光粒子海，同心环从中心一团暖光里荡开
- 中间是 **Merry Christmas** 和「点击观看」按钮

点按钮后：光海淡出、音乐响起、圣诞树从地面生长，然后进入正常循环。

## 画面构成

- **极光天空**：程序生成的光帘纹理，缓慢漂移 + 斜切摆动
- **双层辉光**：1/8 大半径光晕 + 1/6 紧致亮部溢光，叠加出电影感
- **上升星火**：地面附近不断有微小光点缓缓升起
- **流星**：每隔十几秒，天空划过一颗
- **点击爆散**：点画面任意处炸开一簇星光
- **视差**：鼠标移动时整个场景轻微跟随
- **音乐律动**：辉光跟着节拍轻微起伏

## 开场动画与交互

打开页面后会自动播放约 4 秒的开场：

1. 星空浮现，地面光环由中心向外扩散
2. 圣诞树从地面**旋着生长**出来（每个粒子按高度依次归位）
3. 树顶爱心弹出，辉光闪一下
4. 祝福文字与音乐按钮浮现，进入常速旋转

交互：

- **拖动画面**左右旋转，松手有惯性，之后恢复自动旋转
- 右上角音符按钮播放 / 暂停音乐

## 音乐

右上角音符按钮点一下，播放《Jingle Bells》音乐盒版本（再点一下暂停）。

音频是 **Web Audio 实时合成**的，不加载任何音频文件，所以整站仍然只有一个 HTML，不涉及版权素材。

## 实现要点

- 点云分布沿用 `tree.py`，并给每个粒子加了随机亮度：多数是暗尘，少数是亮闪，避免糊成一片白。
- 用**深度分桶 + 画家算法**逐像素绘制，保证前后遮挡正确。
- 辉光是把画面降采样到 1/8 后模糊放大、以滤色叠加，形成真实的光晕。
- 低端设备会自动降低内部分辨率保帧率；竖屏手机自动改为居中排版并缩放整棵树。
