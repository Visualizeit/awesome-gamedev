# 游戏开发资料索引

记录和索引发现的游戏开发资料。

## 工具与素材

### 寻路与相机

- [navcat](https://github.com/isaac-mason/navcat) — JavaScript 导航网格库，支持为有地面的 3D 场景构建和查询导航网格。
- [klipp](https://github.com/pmndrs/klipp) — 受 Unity Cinemachine 启发的 Web 相机工具库。

### 程序化生成

- [WaveFunctionCollapse](https://github.com/mxgmn/WaveFunctionCollapse) — 从单个样例生成位图或瓦片地图的算法。
- [MarkovJunior](https://github.com/mxgmn/MarkovJunior) — 基于模式匹配和约束传播的概率式编程语言，附有程序化生成示例。
- [TextureSynthesis](https://github.com/mxgmn/TextureSynthesis) — 基于样例的纹理合成实现。
- [greedytile](https://github.com/GeEom/greedytile) — 用随机贪心算法生成像素图案。
- [FastNoise2](https://github.com/Auburn/FastNoise2) — 使用 SIMD 加速的 C++17 噪声库，可通过节点图组合 Perlin、Simplex 等噪声。

### 像素美术

- [RD Flow 64](https://retrodiffusion.ai/rd-flow) — 在线生成 64×64 像素图，支持指定调色板和透明背景。
- [xprite-pixelate](https://github.com/rhinoc/xprite-pixelate) — 将普通图像转为像素画，也可恢复 AI 生成或放大后的像素画网格。
- [pixel-art-fixer](https://github.com/Retro-Diffusion/pixel-art-fixer) — 将图像转换成像素画的工具。
- [nibblitseg](https://github.com/Angais/nibblitseg) — 根据文本提示分割 32×32 像素图中的部件。
- [LPC Spritesheet Character Generator](https://github.com/liberatedpixelcup/Universal-LPC-Spritesheet-Character-Generator) — 在线组合 LPC 角色素材并导出精灵表，素材署名要求见项目说明。
- [Agent Sprite Forge](https://github.com/0x0funky/agent-sprite-forge) — 面向 AI 编程助手的精灵动画工具，可从一张角色图生成动作并导出精灵表、透明 PNG 帧或 GIF。
- [pixel-sprite-generator](https://github.com/zfedoran/pixel-sprite-generator) — 用组合算法生成复古像素精灵的 JavaScript 库。
- [sprite-stacking](https://github.com/danielwh2/sprite-stacking) — 面向 AI 编程助手的技能，从四张正交像素视图提取分层切片，再叠放渲染出可旋转的伪 3D 精灵。
- [pxl（claude-pxl 分支）](https://github.com/augusto-scarvalho/claude-pxl) — 用 JavaScript 或 TypeScript 绘制像素画，支持浏览器实时预览，并可导出精灵表、GIF、法线贴图和 Aseprite 文件。
- [Codixel](https://github.com/mankidev/codixel) — 用于制作像素画的 Claude Code 技能，提供从参考图到游戏精灵、角色动画和火焰、烟雾等特效的工作流程，强调逐帧检查和在游戏场景中预览。
- [Pixelbolt](https://github.com/skulitom/Pixelbolt) — 用可编辑的 JSON 配方生成像素精灵、瓦片和动画特效，提供 CLI、MCP 和本地浏览器编辑器，可导出精灵表、纹理图集、APNG 和 GIF。
- [pixelcore](https://github.com/xikhar/pixelcore) — 面向 AI 编程助手的像素游戏与动画制作技能，内置 WebGL2 引擎，可用分层场景、材质和动态光照制作像素画面与循环动画。

### 2D 角色动画

- [Keshin2D](https://github.com/rotejin/Keshin2D) — 基于 WebGL2 的浏览器 2D 虚拟形象工具，可从单张角色图制作可动模型，支持摄像头面部追踪、麦克风口型同步，以及头发和饰品摆动。

### 3D 建模与动画

- [sand3d](https://github.com/Sandflow-ai/sand3d) — 基于 Blender Python API 的建模库，面向大语言模型，可用简短的 Python 程序构建 3D 零件、关节、装配体和自然场景元素。
- [MotionBricks](https://github.com/NVlabs/motionbricks) — NVIDIA 的实时角色动作生成模型，可在已有姿态和目标姿态之间生成过渡动作，并组合跨越、坐下等交互，附预训练模型和 Python 演示。

### 光照、着色器与特效

- [Sprite Fusion Sprite Normals](https://github.com/Hugo-Dz/spritefusion-sprite-normals) — 为精灵图和动画精灵表生成法线贴图。
- [Pixel Art Normal Map Lab](https://github.com/kumi0708/pixel-art-normal-map-lab/) — 从像素画轮廓生成法线贴图，并实时预览 2D 点光源效果。
- [xprite-lighter](https://github.com/rhinoc/xprite-lighter) — 为像素画生成法线贴图、光照遮罩和重新打光后的渲染图。
- [xprite-phase](https://github.com/rhinoc/xprite-phase) — 为 2D 像素画添加积雪、降雨等 2.5D 特效，并支持保留调色板的重新打光。
- [shader-skills](https://github.com/gokayfem/shader-skills) — 面向 AI 编程助手的程序化 GLSL 资源，包含交互示例、着色器打包和检查工具。
- [shell-texturing](https://github.com/Neokoldstudio/shell-texturing) — 用多层纹理模拟毛发、苔藓等蓬松表面的 Godot 3D 着色器。
- [pixelfx](https://github.com/patch-gg/pixelfx) — 由代码实现的像素特效库，涵盖火焰、爆炸、天气和界面效果，可在线预览、改色和导出精灵表。
- [Blur Playground](https://github.com/aras-p/blur-playground) — 用 WebGPU 对比和测试多种图像模糊算法，包含适合大模糊半径并支持分别调节横纵方向的 Smol Gaussian。
- [Universal Transition Shader](https://github.com/cashew-olddew/Universal-Transition-Shader) — 将方向擦除、径向擦除、形状揭幕和溶解等效果整合到同一个可配置的 Godot 转场着色器中。
- [LutLight2D](https://github.com/NullTale/LutLight2D) — 面向 Unity URP 2D 的像素画光照工具，为调色板中的每种颜色设置明暗色阶，再根据光照亮度查表换色，保留自定义调色板的风格。

### 音效

- [Lumina SFX](https://github.com/LuminaBench/lumina-sfx) — 面向编程助手的离线音效工具，支持编辑和叠加音效，并导出 WAV。
- [earshot](https://github.com/Leonxlnx/earshot) — 面向编程助手的音效工具，可根据自然语言描述用代码合成音效，在本地 CPU 上运行并导出 WAV。

### 游戏引擎与开发工具包

- [Pyxel](https://github.com/kitao/pyxel) — 用 Python 制作复古风格游戏的引擎，内置图像和瓦片地图编辑器。
- [Ritmo](https://github.com/typeonce-dev/ritmo) — 面向 AI 编程助手的游戏开发工具包，涵盖实体组件系统（ECS）、素材、特效、音效和音乐。
- [Ludo CLI](https://github.com/Ludo-AI/ludo-cli) — 游戏素材生成命令行工具，支持精灵动画、3D 模型和音频，也可为现有图像生成法线贴图，或随新生成的图像和精灵表一并导出法线贴图。
- [awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) — 面向 AI 编程助手的跨引擎游戏开发技能集，可按引擎和任务选择技能，覆盖 Godot、Unity、Unreal 和 Phaser 等。

### 素材包

- [Isometric Exteriors PHC（Pixel Heat City）](https://pixel-salvaje.itch.io/phc-pixel-heat-city) — 制作中的等距像素城市室外素材包，包含建筑、车辆和一名带八方向动画的 32 像素角色。
- [PVFX Foundry](https://nerijs.itch.io/pvfx-foundry) — 收录 353 种 CC0 像素特效，提供透明精灵表和 JSON 元数据，可在浏览器中预览、改色和调整形状，并导出为 Godot、Unity、Phaser 等工具可用的格式。
- [Valley 植物图鉴](https://valley.kogus.dev/catalog/) — 根据真实植物的形态程序化生成的 3D 草花目录，收录 28 个物种，每种提供两个可下载的 GLB 模型，并附花朵或花穗特写和植物志链接。

## 教程、文章与博客

### 专题博客

- [SpriteCook Blog](https://www.spritecook.ai/blog) — 面向 2D 游戏开发的像素美术和技术教程，覆盖精灵动画、瓦片地图、平台跳跃手感、相机跟随、光照和特效，多篇附有 Godot 实现或 Unity 设置。
- [Red Blob Games](https://www.redblobgames.com/) — Amit Patel 的交互式游戏算法教程，用可操作的图解讲解 A* 寻路、流场寻路、六边形网格和程序化地图生成。
- [SLYNYRD Pixelblog Catalogue](https://www.slynyrd.com/pixelblog-catalogue) — Raymond Schlitter 的像素美术教程目录，涵盖俯视角色动画、行走与攻击动作、瓦片、等距场景和风景背景，也有《银河战士》《恶魔城》等游戏的美术案例分析。
- [The Blog of Maxime Heckel](https://blog.maximeheckel.com/) — 涵盖着色器、Web 实时 3D 和前端开发的技术博客，结合交互式演示、可视化和分步讲解介绍图形技术。

### 相机、移动与物理模拟

- [2D Vehicles](https://patkerr.co.uk/2d-vehicles/) — Pat Kerr 介绍 1996 年的 2D 车辆物理原型，并提供可在网页上体验的重制版。
- [8 种 2D 相机跟随技巧](https://www.spritecook.ai/blog/2d-camera-follow-dead-zone-look-ahead) — 讲解平滑跟随、死区、前瞻和双目标构图，附 Godot 示例和 Unity Cinemachine 设置。
- [改善平台跳跃手感的 9 种方法](https://www.spritecook.ai/blog/platformer-jump-feel-variable-height-coyote-time-wall-jump) — 讲解可变跳跃高度、土狼时间、跳跃输入缓冲和蹬墙跳，附 Godot 示例。
- [用 Verlet 物理模拟 2D 披风和布料](https://www.spritecook.ai/blog/2d-cape-cloth-physics-verlet-pixel-art) — 用粒子和约束模拟布料，再将渲染位置对齐到像素网格，附 Godot 示例。
- [用 Boids 模拟 2D 鸟群和鱼群](https://www.spritecook.ai/blog/boids-flocking-birds-fish-2d-game) — 用分离、对齐和聚合三条规则模拟群体运动，附 Godot 示例项目。

### 玩法反馈与界面

- [改善 2D 打击感的 8 种方法](https://www.spritecook.ai/blog/hit-stop-hit-flash-knockback-screen-shake) — 结合命中停顿、受击闪光、击退和屏幕震动等手段，附帧数参考和 Godot 示例。
- [表现无敌帧的 13 种方法](https://www.spritecook.ai/blog/invincibility-frames-2d-blink-flash) — 用闪烁、粒子或护盾等效果表现受击后的无敌状态，附 Godot 和 Unity 示例。
- [像素游戏的 8 种屏幕转场](https://www.spritecook.ai/blog/pixel-art-screen-transitions) — 演示抖动渐隐、像素化、开合遮罩等效果，附 Godot 着色器和切换场景的脚本。
- [制作像素风物品栏与拾取界面](https://www.spritecook.ai/blog/pixel-art-inventory-ui-loot-window) — 用九宫格切片制作可缩放边框，并为不同稀有度设计揭晓动效和音效。

### 程序化生成

- [用波函数坍缩生成像素地图](https://www.spritecook.ai/blog/wave-function-collapse-explained) — 从瓦片邻接规则讲起，以分两轮生成的像素村庄为例，附 Godot 示例。
- [Wang 瓦片详解](https://www.spritecook.ai/blog/wang-tiles-explained) — 通过匹配瓦片边缘来铺设连续纹理，减少重复纹样。
- [双网格自动铺砖详解](https://www.spritecook.ai/blog/dual-grid-tilesets-explained) — 讲解如何用双网格和 15 张瓦片处理地形边角，附示意图和掩码表。
- [15 块自动铺砖瓦片详解](https://www.spritecook.ai/blog/autotile-tilesets-explained) — 解释每块瓦片的用途，以及 Godot、Unity 和 Tiled 如何选取地形边角，附模板。
- [如何验证银河恶魔城生成地图可以通关](https://seosoyoung.eiaserinnys.me/digest/metroidvania-world-generator-proven-completable) — 韩文技术解析，介绍如何生成带能力门槛的环状任务图、将房间放入 2D 网格，再用与实际游玩共享的物理规则验证可达性和通关路径。

### 像素美术

- [Pixel Art Tutorial](https://androidarts.com/pixtut/pixelart.htm) — Android Arts 的像素画教程，从绘画角度讲解造型简化、像素级优化及复古硬件限制，附绘制实例。教程尚未完稿。
- [像素完美渲染设置指南](https://www.spritecook.ai/blog/pixel-perfect-pixel-art-game-settings) — 排查像素画模糊、像素大小不一等问题，附 Godot 和 Unity 设置。
- [用精灵堆叠制作伪 3D 像素车辆和道具](https://www.spritecook.ai/blog/sprite-stacking-pixel-art) — 从四个平面视图提取切片，再堆叠渲染出可旋转的物体，附 Python 和 Godot 示例。

### 图形硬件与渲染原理

- [GBA 图形原理（一）· 位图、瓦片与调色板](https://layle.me/posts/gba-graphics-1-tiles/) — 用真实游戏画面拆解 Game Boy Advance 如何直接显示位图，或用瓦片、地图和调色板组装画面。

### 光照与着色器

- [从精灵轮廓生成法线贴图](https://www.spritecook.ai/blog/pixel-art-normal-maps-from-outline) — 讲解从轮廓推导法线的步骤，附 Python 实现和 Godot 着色器。
- [用 2D 阴影投射实现火把光照和战争迷雾](https://www.spritecook.ai/blog/2d-shadowcasting-torchlight-fog-of-war) — 用同一套视野算法计算墙体遮挡、战争迷雾和敌人视线，附 Python 和 Godot 示例。
- [用颜色查找表实现像素游戏的昼夜循环](https://www.spritecook.ai/blog/pixel-art-day-night-cycle-color-lookup-table) — 为不同时间段映射调色板中的每种颜色，附 Godot 示例。
- [用 CRT 着色器还原像素画的老电视效果](https://www.spritecook.ai/blog/crt-shader-pixel-art) — 解释 CRT 为何能让棋盘抖动产生色彩混合，并提供 WebGL 和 Godot 的单遍 CRT 着色器。
- [角色被树木或墙体遮挡时的 8 种显示方式](https://www.spritecook.ai/blog/2d-see-through-fade-dither-cutout-silhouette) — 比较淡出、抖动透明、挖孔和轮廓等处理，附 Godot 脚本与着色器。

### 视觉特效

- [VFX 美术师的色彩理论入门](https://www.vfxapprentice.com/blog/color-101-vfx-artists) — 从色轮、RGB 和 HSV 讲起，介绍如何用调色板和风格指南为视觉特效配色。
- [为 2D 视差背景添加空气透视](https://www.spritecook.ai/blog/2d-parallax-background-atmospheric-perspective) — 按距离将各层颜色向天空色混合，增强远近感，附 Godot 着色器。
- [为像素场景制作积雪和结冰效果](https://www.spritecook.ai/blog/2d-pixel-art-snow-and-ice) — 复用原有素材，实现地面与树木分阶段积雪，以及池塘从岸边开始结冰。
- [用一张轨迹纹理制作脚印、压草和水波](https://www.spritecook.ai/blog/2d-trail-render-texture-snow-grass-water) — 将角色经过的位置写入渲染纹理，让雪地、草丛和水面分别读取并响应轨迹。
- [制作俯视视角的可交互高草](https://www.spritecook.ai/blog/interactive-tall-grass-top-down-pixel-art) — 用 Y 轴排序和弹簧模拟，让草丛遮挡角色、向两侧倾斜并逐渐恢复。
- [让像素树木随风摆动](https://www.spritecook.ai/blog/pixel-art-trees-wind-animation) — 固定树干，以整像素位移驱动叶簇，模拟风波和阵风，附 Python 和 Godot 示例。
- [制作带反射和涟漪的像素池塘](https://www.spritecook.ai/blog/pixel-art-pond-water-reflections-ripples) — 分层实现水深、天空光、树影倒映、岸边过渡和涟漪。
- [用距离场生成 2D 水岸](https://www.spritecook.ai/blog/2d-water-shoreline-distance-field) — 烘焙到岸线的距离，让浅滩、泡沫和波浪沿着不规则岸线分布，附 Godot 着色器。
- [制作像素药水的液面晃动效果](https://www.spritecook.ai/blog/pixel-art-potion-liquid-slosh) — 用瓶内遮罩、保持液量的倾斜液面和阻尼弹簧模拟拖动时的晃动，附 Godot 示例。
