

# 🍰 XXG_Tphaibao_Lora
> **专为 Qwen-Image 打造的中文甜品/奶茶/糖水/蛋糕海报设计 LoRA：**
>

![](https://img.shields.io/badge/License-CreativeML%20Open%20RAIL--M-blue.svg)  ![](https://img.shields.io/badge/Base%20Model-Qwen--Image%20(20B)-orange.svg)  ![](https://img.shields.io/badge/Version-2.0.0-green.svg)  ![](https://img.shields.io/badge/Topic-Food%20Poster%20Design-pink.svg)

本 LoRA 模型基于阿里通义千问团队开源的 **Qwen-Image-2512**基础模型进行微调，专注于**中式甜品、新式茶饮、广式糖水及西式蛋糕**的商业海报设计。

结合 Qwen-Image 强大的**中文文本渲染能力**，本模型不仅能生成诱人食欲的美食主体，还能完美呈现**菜单价格、促销标语、品牌名称**等中文文字信息，解决传统 AI 生图“字不可用”的痛点，一键生成可直接商用的美食海报草案。

您可以通过huggingface.co下载：https://huggingface.co/xixiaogua/xxg_tphaibao_lora

## ✨ 核心特性 (Features)
+ **🇨🇳**** 中文文字完美渲染**：利用 Qwen-Image 原生优势，海报中的“新品上市”、“¥19.9”、“鲜果茶”等中文字体清晰、排版专业，无乱码。
+ **🍮**** 垂直领域专精**：针对奶茶（珍珠/鲜果）、糖水（炖品/羹）、蛋糕（奶油/切件）、中式甜点（糕点/酥皮）进行深度训练，食物质感（光泽、热气、纹理）极佳。
+ **🎨**** 商业海报构图**：内置多种商业摄影构图逻辑，包括居中特写、对角线构图、留白文案区等，适配电商主图、朋友圈海报、菜单设计。
+ **💡**** 光影与氛围**：自动匹配适合美食的暖色调、自然光或霓虹灯效，增强食欲感。
+ **⚡**** 轻量高效**：LoRA 架构，加载速度快，可与其他风格 LoRA 叠加使用（如特定品牌色、节日主题）。

## 📋 模型信息 (Model Info)
| 项目 | 详情 |
| :--- | :--- |
| **基座模型** | Qwen-Image (20B MMDiT) |
| **模型类型** | LoRA (Low-Rank Adaptation) |
| **训练数据** | 高质量美食摄影图、商业海报设计案例、菜单排版素材、甜品特写 |
| **推荐触发词** | `food_poster_cn`, `dessert_ad`, `chinese_menu_design` |
| **适用场景** | 奶茶店新品海报、蛋糕店宣传图、糖水铺菜单、电商详情页、社交媒体配图 |
| **文件格式** | `.safetensors` |
| **推荐权重** | `0.7` - `0.9` |


## 🚀 快速开始 (Quick Start)
### 1. 环境准备
确保已部署 **Qwen-Image** 基础模型，并使用支持 LoRA 的推理框架（如 DiffSynth-Studio, ComfyUI-QwenImage 等）。

### 2. 安装与放置
将下载的 `.safetensors` 文件放入 LoRA 目录：

+ **ComfyUI**: `ComfyUI/models/loras/`
+ **DiffSynth-Studio**: `models/loras/`

### 3. 基础用法
在正向提示词中加入触发词，描述具体的美食和文案内容。

**推荐权重 (Strength):** `0.8`

> _提示：若需要更强的食物质感，可调至 0.9；若需要更自由的构图，可降至 0.7。_
>

## 💡 提示词指南 (Prompt Guide)
本模型的核心优势是 **“美食主体 + 中文文案”** 的一体化生成。

**通用公式：**

```latex
[触发词], [具体美食描述], [海报文案内容], [构图/视角], [光影/风格], [背景]
```

### 🌟 示例 1：
> **Prompt:**
>

```latex
一杯桂香糯米奶茶盛放在白色瓷杯中,表面撒满干燥桂花碎末,放置于深棕色圆形木质托盘之上,旁边配有银色金属勺子,勺柄旁散落几片黄色桂花,背景为浅奶油色纯色平面,左上方及底部边缘装饰有新鲜盛开的黄色桂花簇拥搭配嫩绿色叶片,饮品正上方叠加醒目的棕褐色艺术字体“桂香糯米奶茶”,顶部附带一行小字号英文字样“OSMANTHUS AND STICKY RICE MILK TEA”,右侧垂直排印“假日限定暖心上线！”字样,整幅画面光线柔和均匀来自正面偏上的方向,呈现出温暖明亮的氛围,
```

**LoRA Weight:** 0.8

### 🌟 示例 2：
> **Prompt:**
>

```latex
一整半个芒果的固体杨枝甘露甜品,芒果上面平铺着一层白色的奶酪，奶酪顶部均匀覆盖粉色晶莹剔透的西柚果肉粒,表面装饰两朵小白雏菊形状的白巧克力和两颗蓝莓,旁边搭配切好的芒果丁与半个西柚,背景为纯浅棕色,上方配有醒目的白色立体艺术中文字“奶酪固体杨枝甘露”,整体呈现柔和均匀的柔光照明效果,食物造型饱满诱人,属于平面食品广告海报设计风格
```

**LoRA Weight:** 0.85

### 🌟 示例 3：
> **Prompt:**
>

```latex
两款奶酥糕点放置在椭圆形浅棕色木质托盘上,糕点表面呈现螺旋玫瑰造型,层次分明,中心点缀几粒橘黄色碎屑,外层包裹半透明薄皮,内部夹杂淡绿色馅料,托盘边缘散落数枚白色茉莉花苞,右侧上方垂悬一簇盛开的白色茉莉花朵搭配翠绿叶片,左上角配有竖排毛笔书法“清香茉莉 奶酥糕”,旁注“久食不腻 软糯醇香”字样及小型装饰性图案,背景为带有阳光斑驳阴影效果的深棕木质桌面,光线自顶部投射,
```

**LoRA Weight:** 0.9

## ⚙️ 推荐参数设置 (Recommended Settings)
+ **Sampling Steps**: 30 - 50 (保证文字和食物细节的清晰度)
+ **CFG Scale**: 3.5 - 7.0 (过高可能导致食物颜色过饱和)
+ **Resolution**: 
    - **竖版海报 (手机/朋友圈)**: 768x1280 或 896x1536
    - **横版海报 (电商/菜单)**: 1280x720 或 1536x896
    - **正方形**: 1024x1024
+ **Negative Prompt**:

```latex
blurry text, wrong characters, distorted food, melted plastic look, low resolution, watermark, signature, messy layout, too many items, ugly font, english text mixed (if you want pure chinese), bad anatomy of food
```

| 类别 | 英文提示词重点 | 中文提示词重点 |
| :--- | :--- | :--- |
| **奶茶类** | `milk tea, fresh fruit, condensation` | <!-- 这是一张图片，ocr 内容为： -->
![](assets/milk_tea_example.png)奶茶、新鲜水果、凝结水珠 |
| **蛋糕类** | `chocolate cake, luxury, gold leaf` | <!-- 这是一张图片，ocr 内容为： -->
![](assets/cake_example.png)巧克力蛋糕，奢华的，金箔包裹 |
| **糖水类** | `peach gum, steam, ceramic bowl` | <!-- 这是一张图片，ocr 内容为： -->
![](assets/soup_example.png)桃胶、水蒸汽、陶瓷碗 |
| **中式糕点** | `mooncake, pastry, traditional` | <!-- 这是一张图片，ocr 内容为： -->
![](assets/pastry_example.png)月饼，糕点，中国传统 |


## ⚠️ 局限性与注意事项 (Limitations)
1. **文案长度**：建议海报主标题控制在 **4-8 个汉字** 以内，副标题或价格可适当增加。过长文本可能导致排版拥挤或字体变小。
2. **复杂表格**：本模型擅长生成“标题 + 短句 + 价格”的海报形式，不适合生成复杂的完整菜单表格（多行多列数据）。
3. **特定品牌 Logo**：模型无法生成您特定的品牌 Logo 图形，建议生成海报后，使用 PS 或其他工具后期合成品牌 Logo。
4. **食物一致性**：虽然食物质感逼真，但每次生成的具体配料分布（如珍珠数量、水果位置）会有随机性，可通过固定 Seed 值复现。
5. **商用建议**：生成的图片可作为设计草案或直接使用，但涉及具体价格、促销信息请务必人工核对。

## 🤝 贡献与反馈 (Contributing)
欢迎分享您使用本模型生成的精美海报！

+ **留言反馈**: 我会看到立即回复
+ **作品分享**: 社交媒体标签 `#XXG` `#AI美食海报`

## 📄 许可证 (License)
本 LoRA 模型遵循 **CreativeML Open RAIL-M** 协议开源。

+ ✅ 允许个人学习、研究和使用。
+ ✅ 允许商业用途（请遵守基座模型 Qwen-Image 的许可协议）。
+ ❌ 禁止用于生成虚假广告、误导性食品宣传或违法内容。

---

