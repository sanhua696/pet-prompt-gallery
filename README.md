# Pet Prompt Gallery · 轻量精选版

1,628 条图像提示词，13 个分类。每条附一张本地 WebP 预览图，不依赖第三方图床。含**性感写真**，请按受众和使用场景决定是否展示该分类。

## 读取方式

1. 读取 [index.json](index.json) 的 `categories`。每项含分类 `id`、中文 `name`、条数 `count` 和 JSON 路径 `path`。
2. `categories/*.json` 的根节点是数组。每条恰含 `id`、`title`、`prompt`、`category`、`tags`、`coverUrl`。`id` 是字符串，`category` 为中文分类名，`tags` 为字符串数组。
3. `path` 相对于 `index.json` 所在目录。`coverUrl` 是可直接使用的完整地址：`https://raw.githubusercontent.com/sanhua696/pet-prompt-gallery/main/images/<分类 ID>/<条目 ID>.webp`。图片保存在本仓库的 `images/` 目录。

## 分类

| 分类 | ID | 条数 |
| --- | --- | ---: |
| [海报设计](categories/poster.json) | `poster` | 150 |
| [动漫二次元](categories/anime.json) | `anime` | 150 |
| [插画艺术](categories/illustration.json) | `illustration` | 150 |
| [人像写真](categories/portrait.json) | `portrait` | 150 |
| [性感写真](categories/sexy.json) | `sexy` | 150 |
| [产品电商](categories/product.json) | `product` | 137 |
| [建筑空间](categories/architecture.json) | `architecture` | 64 |
| [车辆机械](categories/vehicle.json) | `vehicle` | 107 |
| [游戏原画](categories/game.json) | `game` | 88 |
| [画风图鉴](categories/styles.json) | `styles` | 32 |
| [随手拍](categories/snapshot.json) | `snapshot` | 150 |
| [视觉风格食谱](categories/cookbook.json) | `cookbook` | 150 |
| [NanoBanana精选](categories/nanobanana.json) | `nanobanana` | 150 |

前 11 类每类最多 150 条，小分类全收，大分类按子类分散选取。建筑空间、车辆机械各有两条不同提示词共用相同画面，分别保留。视觉风格食谱使用完整 `prompt_template`，花括号变量可按需填写。Nano Banana 仅选带有可解码本地配图的案例。预览图按原比例缩小并重新编码，不是原始大图。

## 来源与使用

感谢 [lukaizj/prompt-gallery](https://github.com/lukaizj/prompt-gallery)、[VigoZhao/AI-Visual-Prompt-Cookbook](https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook) 和 [xianyu110/awesome-nanobananapro-prompts](https://github.com/xianyu110/awesome-nanobananapro-prompts) 及原作者。上游项目含 MIT 许可，Cookbook 模板另适用 CC BY 4.0，图片不统一按 MIT 授权。详见 [NOTICE.md](NOTICE.md)。
