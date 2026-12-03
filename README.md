# Merry Christmas

一棵用原生 WebGL2 手写渲染器画出来的圣诞树——无引擎、零依赖、零构建，打开 `christmas.html` 就能跑。

## 在线预览

**https://follow368.github.io/merry-christmas/**

## 特性

- **单文件**：所有 HTML / CSS / JavaScript / 内嵌字体都在一个 `christmas.html` 里，不依赖任何 CDN 或构建工具
- **零依赖**：无引擎、无外部脚本，字体 base64 子集化内嵌，离线可运行
- **开场动画**：引导星坠落 → 星引导树生长 → 星云散开 → 照片环绕
- **交互**：点击照片查看单张聚焦、双击树身收拢星云、360° 自由拖拽环视
- **自适应**：桌面端 / 移动端竖屏布局自动切换，毛玻璃拟态 UI
- **性能**：对象池 + 实例化精灵批量绘制，自定义后处理链（两级降采样高斯模糊 + 横向拉丝）

## 技术栈

- **原生 WebGL2** — 手写渲染器（无引擎、无框架、无打包）
- **原生 HTML / CSS / JavaScript** — 单文件交付，334 KB，零外部依赖
- **GLSL ES 3.00** — 自定义后处理链：场景 → 亮部提取（阈值 0.85，输出至 1/2 分辨率）→ 两级高斯模糊（1/2、1/4 分辨率，各横竖两个 pass）→ 横向拉丝（21 tap 可分离高斯）→ 合成（色差 / 两级辉光 / halation / 镜头脏斑 / 电影曝光曲线 / 色温漂移 / 暗角 / 胶片颗粒）

## 本地运行

直接用浏览器打开即可：

```bash
# 方式一：直接双击 christmas.html

# 方式二：起一个本地静态服务（推荐，避免某些浏览器对 file:// 的限制）
npx serve .
# 或
python -m http.server 8000
```

## 项目结构

```
.
├── christmas.html          # 主文件（单文件应用，含所有代码与内嵌资源）
├── README.md
├── LICENSE                  # MIT
└── .gitignore
```

## 字体授权

项目内嵌字体均采用 SIL OFL 1.1 协议（可商用）：

- Great Vibes — 花体英文
- Ma Shan Zheng — 中文行楷
- LXGW WenKai — 中文楷体
- Noto Serif SC — 中文宋体（系统回退）
- Space Grotesk — 等宽英文

## 致谢

人物与昵称：美羊羊、摘星、馒头、米饭

## License

代码采用 [MIT](./LICENSE)；内嵌字体为 SIL OFL 1.1，详见上文「字体授权」。
