# Image Prompt Studio · 图片提示词工坊

> 先定怎么拍，再写画什么。一个把「一句话想法」变成专业摄影简报式提示词的单文件网页工具，适配 14 个主流图像生成模型。

**English summary:** Image Prompt Studio is a single-file, zero-dependency web app that turns a one-line idea into a professional photography-brief-style prompt, adapted to the dialect of 14 mainstream image models (Midjourney, GPT Image, FLUX, Qwen-Image, Krea, Z-Image, Seedream, Ideogram, Gemini Nano Banana, MiniMax H3 Image, and more). It covers 9 subject types, 12 photography genres plus illustration, a 9-layer shooting brief, named lighting setups, film simulations, special lenses, a 1,300+ item material library, conflict checking with one-click fixes, and a result-feedback review loop. Everything runs locally in your browser; optional reference-image analysis and direct generation use your own API key.

![桌面端界面](docs/screenshots/desktop.png)

| 桌面端 | 移动端 |
| --- | --- |
| ![桌面](docs/screenshots/desktop.png) | ![移动](docs/screenshots/mobile.png) |

## 为什么做这个

大多数提示词工具是「素材拼盘」：随机抽姿势、服装、场景拼在一起，经常互相冲突（室内沙发上抽到自行车、35 岁气质抽到可爱托腮）。这个工具反过来：**先按摄影师的工作方式定拍摄方案**（门类 → 布光 → 焦段光圈 → 快门 → 影调），再往方案里填主体与瞬间，所有素材带兼容性标签协调采样，生成前做摄影物理与语义冲突检查。

## 功能

- **14 个模型方言适配**：Midjourney、DALL·E 3 / GPT Image、Stable Diffusion、FLUX、Qwen-Image、MOSS-Image（默认中文长段落，可切英文）、Krea、Z-Image、即梦 / 可灵 / 通义、Gemini Nano Banana、Ideogram、豆包 Seedream、MiniMax H3 Image、通用中英版。同一简报按所选模型的语言与参数格式输出，英文模型不混入未翻译中文。
- **9 种主体类型**：女性人像、男性人像、双人·多人、儿童、动物、物品产品、风景自然、建筑空间、车辆机械。每种有专属槽位（男性发型胡须、动物物种毛色栖息、产品材质与主图/场景图/细节图三档、风景前中后景……），非人像自动隐藏人像素材。儿童主体仅日常服装与场景，严格门控。
- **12 摄影门类 + 绘画插画**：人像美妆、时尚大片、街头纪实、风光、建筑室内、产品、美食、微距、野生动物·体育、航拍、夜景长曝光、电影剧照。每门类有完整预设方案，自动载入布光、焦段、快门与影调。
- **九层拍摄简报**：意图瞬间 → 主体造型 → 前中后景 → 光线物理 → 光学 → 曝光动态 → 色彩影调 → 质感瑕疵 → 模型方言，逐层可展开调整。
- **15 套命名灯光法**：伦勃朗光、蝴蝶光、分光、维米尔光、明暗对照、霓虹黑色、光绘等，主/辅/轮廓/发丝光成套给出。
- **12 种胶片模拟 + 8 种特殊镜头**：Portra、Cinestill 800T、HP5、Velvia 等；移轴、鱼眼、变形宽银幕、光晕、旋焦等。
- **1300+ 素材库**：姿势、服装、发型、表情、场景、光影、道具、妆容、构图、前景、影调、天气、面料等 15 类，带题材/气质/季节/时段/室内外/手部占用等兼容标签。公开版不含成人服装类目。
- **冲突检查与一键修复**：主体锚点、气质一致性、肢体拓扑、摄影物理（焦段-景别、光圈-景深、快门-动态、光向-阴影）逐项检查，手动组合冲突逐条列出并可一键换兼容项。
- **去 AI 感**：抽象词翻译成可执行物理参数（景深、色温、光比、颗粒、真实毛孔），避免空泛质量词堆叠。
- **成图回喂复盘**：贴回实际使用的提示词与原意，逐项查年龄/气质/光线/肢体偏差，生成只改偏差项的定向修正版。
- **身份锚点**：国籍 / 族裔 / 年龄 / 性别作为受保护主体词，翻译、精简、随机发色都不丢失，14 个模型逐个复核。
- **灵感画廊 + 模板变量**：45 个原创案例瀑布流（多维筛选、一键套用可撤销、随机漫游翻牌 / 换一批、模型适配筛选与计数、画风色板）与 15 个填空模板（必填变量未填会拦截，不静默进提示词；含信息图 / UI 界面 / 品牌身份包 / 文档出版物 / 旅行手账 5 个文字排版模板）。
- **四季服装 + 裙型图鉴**：服装库按春夏秋冬与场景类重组、季节联动协调抽取、颜色 + 面料 + 单品描述词序；裙型图鉴 12 型 × 6 套共 72 套（短裙仅成年女性主体），公开版服装共 397 套。
- **CCD 卡片机直闪档**：硬闪、背景压暗、彩色噪点、哑光毛孔皮肤的真实感档位，14 个模型适配。
- **整卡双槽**：32 张原创预制角色卡一键套用，配方收敛为整卡 + 姿势双槽、只换姿势、身份造型锁定，可退出回三槽位。
- **GPT Image 参考图编辑**：6 种编辑类型、「保留什么 / 只改什么」分离与强约束句（结构思路吸收自 gpt-image2.canghe.ai，CC BY 4.0，句式原创改写）。
- **角色卡链路**：角色档案库、参考图建卡、真生成卡图、用卡锁脸；配方三槽（身份 / 服装 / 姿势）、姿势五视图、角色设定集四模板（含 3:2 复合拆解版）、独立鞋履槽位。
- **汉服东方美学**：五段式写法（形制 / 配色 / 面料纹样 / 配饰减法 / 场景），40 套朝代预设，朝代一致性与首饰堆叠检查。
- **面部特写 · 大头照门类**：三档景别专属槽位，妆容 13 项 + 皮肤 10 项量化，手部护栏按是否入画注入。
- **手机随手拍真实感档**：含场景预设与杂乱三级，规格块逐段写「要 + 不要」。
- **风格复刻参数表**：参考图量成 13 类参数表，只换长相 / 衣服 / 物品三样，脸须与原图明显不同，附复量验收清单。
- **收藏 / 历史 / 组合保存**、图内文字设置、详情档位与三变体、全模型并排对比。
- **参考图反推与直接生图（可选）**：使用你自己的 OpenAI 兼容 API Key，密钥只存在浏览器本地，不上传任何第三方服务器（见隐私说明）。

## 快速开始

零依赖、零构建，单文件 `index.html`：

```bash
git clone <仓库地址>
cd image-prompt-studio
# 直接用浏览器打开 index.html，或起一个静态服务器
python3 -m http.server 8000
# 访问 http://localhost:8000
```

也可以部署到 GitHub Pages：仓库已附 `.github/workflows/pages.yml`，在仓库 Settings → Pages 中选择 GitHub Actions 即可。

## 隐私说明

- 工具本体完全在浏览器本地运行，不收集、不上传任何数据。
- 收藏、历史、组合保存在浏览器 localStorage。
- 参考图反推与直接生图为可选功能，需要你自行填写 OpenAI 兼容接口的 API Key；密钥默认只存 sessionStorage（勾选记住才存 localStorage），请求直接发往你填写的接口地址，不经过本项目任何服务器。请勿在公共设备上保存密钥。

## 路线图

- [ ] 摄影师风格参照库（风格倾向描述）
- [ ] 产品/风光/时尚题材模板字段补强
- [ ] 生成前成功标准与变体评分排序
- [ ] 素材库持续扩充与多语言界面
- [ ] 提示词批量导出（CSV / JSON）

## 参与贡献

见 [CONTRIBUTING.md](CONTRIBUTING.md)。素材、门类预设、模型方言修正都欢迎 PR。

## 许可证

[MIT](LICENSE)
