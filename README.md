# Merry Christmas · 3D Christmas Tree

一个单文件 Three.js 圣诞树场景，直接打开 `index.html` 即可运行（需要联网加载 three.js）。

## 特性

- **程序化针叶**：不用实心锥体，针叶簇用 canvas 程序化贴图 + 交叉卡片 + `alphaTest` 裁边，三张不同随机贴图分三组实例化轮换，近看是密集针叶而不是一排硬刺
- **建模细节**：三层低频起伏的树冠轮廓、枝干骨架、枝上积雪、木纹树干、带鼓腹的拼板木桶 + 金箍、灯串电线与金属灯座、水滴形挂饰、树顶五角星（内芯 + 星芒）
- **互动**
  - 点击彩球：荡起来
  - 点击灯珠：该颗灯泡换色
  - 点击礼物：纸盒摇晃（每次打开随机 5–8 个礼物，位置、配色、大小都随机）
  - 点击树顶星：雪花在镜头前聚成 `shun`
  - 右侧拉杆：拉一下聚成 `shuan`，松手弹簧回弹
  - 聚字停留一会儿后渐隐消散，天空重新下雪
- **音效**：全部用 Web Audio 程序化合成，右下角可开关
- **UI**：控件统一 iOS 灵动岛药丸风格

## 运行

```bash
# 任选其一
双击 index.html   # 需在仓库目录内（页面引用同目录的 vendor/）
python -m http.server 8000   # 然后访问 http://127.0.0.1:8000
```

仓库里的 `index.html` 通过 importmap 引用**同目录**的 `vendor/`（three.js 0.169.0 及其 OrbitControls / EffectComposer / RenderPass / UnrealBloomPass 源码副本），不依赖任何外部 CDN，因此 GitHub Pages 上打开即可，断外网也能跑（页面字体是可选增强，加载失败会自动回落到系统字体）。

> 另有单文件版本：把 importmap 的两条改成
> `"three": "https://fastly.jsdelivr.net/npm/three@0.169.0/build/three.module.js"` 与
> `"three/addons/": "https://fastly.jsdelivr.net/npm/three@0.169.0/examples/jsm/"`
> 后整个页面即可独立成单个 `.html`（不删掉 `vendor/` 也不影响）。

## 操作

| 操作 | 效果 |
| --- | --- |
| 拖动 / 滚轮 | 旋转、缩放 |
| 点彩球 / 灯珠 / 礼物 | 荡 / 换色 / 摇 |
| 点树顶星 | 雪花拼 `shun` |
| 拖右侧拉杆 | 雪花拼 `shuan`，松手回弹 |

---

Made by SHUN
