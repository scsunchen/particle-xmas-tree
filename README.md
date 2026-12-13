# 鎏金星河 · 圣夜织梦

> 855,918 颗粒子、原生 WebGL2、零框架的 3D 圣诞树。可直接在浏览器播放，也能逐帧渲染 1080p60 母带视频。

**在线预览：** https://scsunchen.github.io/particle-xmas-tree/

声音受浏览器自动播放策略限制，进入页面后点一下「点击进入」即可。

---

## 这是什么

一棵由 85 万颗粒子堆出来的圣诞树：9 层弧形针叶 + 四股金色彩带 + 星海地面 + 8s 超新星 + 顶部星轨光环。所有光点都是 `gl.POINTS`，闪烁、结晶波前、律动波全部在着色器里算，CPU 每帧只更新几个 uniform。

技术栈：原生 WebGL2 + GLSL ES 3.0，没有任何三方库。后处理链为「1.5× 超采样 HDR → 两级阈值泛光 → 变形耀斑 → ACES 色调映射 + 抖动」。

| 项目 | 数值 |
| --- | --- |
| 粒子数 | 855,918 |
| 每帧顶点量 | 约 171 万（主体 + 倒影两趟） |
| 后处理 | 15 个全屏 pass |
| 母带规格 | 1920×1080 / 60fps / CRF 12 |

## 用法

**直接播放**：打开 `index.html`（或上面的在线地址）。支持 URL 参数：

- `?mute` 静音
- `?q=0.75` 渲染分辨率降到 75%，弱机可用
- `?capture=1` 母带模式：固定 1080p + 1.5× 超采样 + `glFinish`，供逐帧截图流程使用

**渲染视频**（需要 Python 3.10+、playwright、ffmpeg）：

```bash
pip install playwright && playwright install chromium

python render_master.py index.html out/final.mp4 \
  --size 1920x1080 --fps 60 --duration 18 \
  --audio audio/mix_final_v10.wav --crf 12
```

脚本会自动给页面加 `?capture=1`，并逐帧调用 `window.render(t)` 后用 ffmpeg 合成，保留 `window.render / window.ready` 的原有契约。

## 相比原始版本的改动

详细清单见 [OPTIMIZATION.md](OPTIMIZATION.md)，要点：

- 补上播放循环与音画同步（原版本只渲染一帧，浏览器打开是静止图）
- 16:9 舞台等比缩放，任意屏宽高比不变形
- 超采样只在母带模式开启：桌面 1.0×、手机 0.9×@1024×576
- uniform 位置缓存、时间常量前置到 JS、泛光 FBO 降为 RGBA8、1:1 渲染省掉 8 次纹理采样
- 手机档跳过整趟倒影 pass、减少泛光迭代、剔除大尺寸柔光粒子
- 音轨 3.3 MB WAV → 287 KB AAC

软件光栅环境实测（仅横向对比）：1080p 播放 5543 ms → 4105 ms；手机视口 5448 ms → 1575 ms。

## 目录

```
index.html                  单文件页面（全部着色器与几何生成都在里面）
audio/mix_final_v10.m4a     18s 音轨（AAC 128k）
render_master.py            逐帧渲染 + 音画封装脚本
OPTIMIZATION.md             优化说明
```

## 版权

- 音轨：**Snigellin - Sakura Tears**，版权归原作者，此处仅作演示用途。
- 代码：基于原作者发布的粒子圣诞树源码包，本仓库为性能与可播放性优化版。转载请保留出处与作者信息；商用请先获得原作者授权。