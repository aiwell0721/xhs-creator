---
name: xhs-creator
description: 小红书专业内容创作助手 — 专注于高质量文案、标题、封面图生成，提供完整的发布包准备。不包含发布功能，仅负责内容创作。
metadata: {"openclaw": {"emoji": "✍️", "requires": {"bins": ["convert"], "anyBins": ["curl"]}}}
---

# ✍️ 小红书专业内容创作助手

**专注内容创作**：标题 + 正文 + 封面图生成，提供完整的发布包准备。

> **注意**：本技能仅负责内容创作，不包含发布功能。发布请使用 `xiaohongshu-skills-main` 技能。

---

## 零、查看可用模型（仅当用户询问时）

当用户询问"有哪些模型"、"当前模型"、"可用模型"、"能用什么模型"时，读取配置文件展示：

```bash
# 查看当前主模型
cat ~/.openclaw/openclaw.json | jq -r '.agents.defaults.model.primary // .agents.defaults.model // "未设置"' 2>/dev/null

# 查看所有可用模型（提供商/模型ID - 名称）
cat ~/.openclaw/openclaw.json | jq -r '.models.providers | to_entries[] | .key as $p | .value.models[]? | "\($p)/\(.id) - \(.name)"' 2>/dev/null
```

---

## 一、文案创作流程

当用户要求写笔记、生成文案、创作小红书内容时，按 **标题 → 正文 → 封面图** 三步执行，每步需用户确认后再继续。

### 1.1 生成标题

**优先使用当前对话模型直接生成**，参考 [references/title-guide.md]({baseDir}/references/title-guide.md) 中的规范生成5个不同风格的标题。

核心要求：每个标题使用不同风格，20字以内，含1-2个emoji，禁用平台禁忌词。

**备用方案**：如果用户明确配置了 `XHS_AI_API_KEY` 环境变量并要求使用指定 API，可调用脚本：
```bash
bash {baseDir}/scripts/generate.sh title "内容摘要"
```

**输出后询问用户**：选择哪个标题？可修改或自定义。默认选第一个。

### 1.2 生成正文

**优先使用当前对话模型直接生成**，参考 [references/content-guide.md]({baseDir}/references/content-guide.md) 中的规范，根据选定标题生成正文。

核心要求：600-800字，像朋友聊天的语气，禁用列表/编号，用自然段落呈现，文末5-10个#标签。

**备用方案**：如果用户明确配置了 `XHS_AI_API_KEY` 环境变量并要求使用指定 API，可调用脚本：
```bash
bash {baseDir}/scripts/generate.sh content "完整内容" "选定标题"
```

**输出后询问用户**：是否满意？可要求修改。确认后进入封面图步骤。

### 1.3 生成封面图

封面图结构：1080x1440（3:4），上半部分为主题图片（1080x720），下半部分为纯色底+标题文字（1080x720）。

#### 1.3.1 询问用户选择封面图片来源

**必须先询问用户**：

> 封面图的主题图片，你想怎么来？
> 1. **AI 自动生成** — 根据文案主题自动生成匹配的图片
> 2. **上传自己的图片** — 提供图片路径，我来帮你拼接封面

#### 1.3.2A 用户选择「AI生成」

**继续询问 prompt 方式**：

> AI图片的提示词，你想怎么来？
> 1. **预设推荐** — 我根据你的文案主题自动生成最佳英文prompt
> 2. **自定义提示词** — 你提供想要的画面描述，我来翻译成英文prompt

**预设推荐**：Agent 参考 [references/cover-guide.md]({baseDir}/references/cover-guide.md) 自动生成英文 prompt，展示给用户确认后执行。

**自定义提示词**：用户描述画面，Agent 翻译/优化为英文 prompt，展示确认后执行。

确认 prompt 后，根据主题从 [references/cover-guide.md]({baseDir}/references/cover-guide.md) 配色库选择底色和字色（必须主动搭配，禁止白底黑字）。

##### 生图模型选择策略

**优先尝试当前对话使用的模型**直接生图（如果当前模型支持图片生成）。Agent 在自己的对话环境中直接调用生图能力：
1. 生成 3:2 比例的主题图片，保存到临时文件（如 `/tmp/xhs_ai_img.png`）
2. 然后调用 cover.sh 时传入 `__USER_IMAGE__:/tmp/xhs_ai_img.png`，跳过脚本内置的 API 调用

**如果当前模型不支持生图**（生成失败或明确不具备图片生成能力），**自动检测可用的生图技能**：

> 当前模型不支持图片生成，检测到以下可用的生图方式：
> 1. **即梦AI (jimeng-ai)** — 已配置火山引擎凭证，支持中文提示词
> 2. **Google Gemini** — 已配置 GEMINI_API_KEY
> 3. **OpenAI / OpenAI兼容API** — 需要提供 API Key 和 Base URL
> 4. **其他方式** — 你来提供图片，我帮你拼接封面

**推荐使用即梦AI (jimeng-ai)**，因为它：
- 支持中文提示词，无需翻译
- 已配置好凭证，可直接使用
- 适合小红书风格的图片生成

用户选择后，设置对应的环境变量再调用 cover.sh：

- **即梦AI (jimeng-ai)**：自动调用 jimeng-ai 技能生成图片，然后传入 `__USER_IMAGE__:/path/to/generated/image.jpg`
- **Gemini**：`GEMINI_API_KEY=xxx bash cover.sh "标题" "prompt" ...`
- **OpenAI兼容**：`IMG_API_TYPE=openai IMG_API_KEY=xxx IMG_API_BASE=https://api.openai.com/v1 IMG_MODEL=dall-e-3 bash cover.sh "标题" "prompt" ...`
- **腾讯云混元生图（AIART）**：`IMG_API_TYPE=hunyuan HUNYUAN_SECRET_ID=AKID... HUNYUAN_SECRET_KEY=... HUNYUAN_REGION=ap-guangzhou bash cover.sh "标题" "prompt" ...`
- **其他方式**：用户提供图片路径，走 `__USER_IMAGE__` 模式

**即梦AI 调用流程**：
1. 将用户描述转换为适合即梦AI的中文提示词
2. 调用 jimeng-ai 技能生成 3:2 比例的图片
3. 获取生成的图片路径
4. 调用 cover.sh 时传入 `__USER_IMAGE__:/path/to/jimeng-image.jpg`

若用户之前已提供过 API Key（本次会话中），后续生图直接复用，无需重复询问。

直接调用 cover.sh 的命令格式（仅当需要脚本内置 API 生图时）：

```bash
bash {baseDir}/scripts/cover.sh "标题文字" "英文prompt" [输出路径] [底色hex] [字色hex]
```

#### 1.3.2B 用户选择「上传图片」

用户提供图片路径后，同样搭配底色和字色，执行：

```bash
bash {baseDir}/scripts/cover.sh "标题文字" "__USER_IMAGE__:/path/to/image.jpg" [输出路径] [底色hex] [字色hex]
```

`__USER_IMAGE__:` 前缀会跳过 AI 生成，直接用用户图片裁剪拼接。

#### 封面图前置要求

- ImageMagick（`convert` 或 `magick`）、中文字体（`fonts-noto-cjk`）
- 生图 API Key（仅脚本内置 API 生图时需要，当前模型直接生图则不需要）

### 1.4 内容创作完成后

**提供标准化的发布包**，按照以下目录结构组织：

```
.openclaw/workspace/xhs_publish/xhs_YYYYMMDD_NNNN/
├── title.txt          # 标题（≤20字符）
├── content.txt        # 正文（≤1000字符）
├── cover.jpg          # 封面图（1080x1440）
└── publish_guide.md   # 发布说明文档
```

**目录命名规则**：
- `YYYYMMDD`：当前日期（如20260313）
- `NNNN`：当天的第N个发布主题，从0001开始递增

**告知用户**：内容创作完成！发布包已保存在标准位置，如需发布到小红书，请使用 `xiaohongshu-skills-main` 技能进行发布。

---

## 二、内容创作最佳实践

### 标题创作规范
- 长度：≤20字符（含emoji）
- 风格：多样化（科技洞察式、对比反差式、数字断言式、问题引导式、比喻创意式等）
- Emoji：1-2个，与内容相关
- 禁忌：避免敏感词、夸大词汇

### 正文创作规范  
- 字数：600-800字
- 语气：朋友聊天式，亲切自然
- 结构：引言 → 主体 → 总结
- 格式：自然段落，避免列表/编号
- 标签：文末5-10个相关话题标签

### 封面图设计规范
- 尺寸：1080x1440（3:4竖屏）
- 构图：上半部主题图 + 下半部标题文字
- 配色：参考配色库，避免白底黑字
- 文字：清晰易读，与背景有足够对比度

---

## 三、与其他技能的协作

### 与 xiaohongshu-skills-main 的协作流程

```
用户需求 → xhs-creator (内容创作) → 标准化发布包 → xiaohongshu-skills-main (发布执行)
```

**标准化发布包位置**：
```
C:\Users\User\.openclaw\workspace\xhs_publish\xhs_YYYYMMDD_NNNN\
```

**发布包格式**：
```
xhs_YYYYMMDD_NNNN/
├── title.txt          # 标题（≤20字符）
├── content.txt        # 正文（≤1000字符）
├── cover.jpg          # 封面图（1080x1440）
└── publish_guide.md   # 发布说明（包含注意事项和字符限制提醒）
```

### 使用示例

**内容创作**：
```bash
# 生成标题
bash {baseDir}/scripts/generate.sh title "OpenClaw小龙虾分析"

# 生成正文  
bash {baseDir}/scripts/generate.sh content "完整分析内容" "选定标题"

# 生成封面图
bash {baseDir}/scripts/cover.sh "标题" "prompt" "/output/cover.jpg"
```

**发布包管理**：
- 自动检测当天已有的发布包数量，递增编号
- 每次创作生成独立的发布包目录
- 便于版本追踪和内容管理

---

## 四、注意事项

1. **专注创作**：本技能仅负责内容生成，不处理发布、登录、搜索等平台操作
2. **字符限制**：标题≤20字，正文≤1000字（实际建议600-800字）
3. **图片要求**：封面图必须是1080x1440尺寸的本地文件
4. **发布分离**：内容创作完成后，使用专门的发布技能进行发布
5. **质量优先**：确保内容原创性、相关性和高质量
6. **目录规范**：严格按照 `xhs_publish/xhs_YYYYMMDD_NNNN/` 结构组织发布包

## 五、故障排查

```bash
# 检查ImageMagick
convert --version

# 检查中文字体
fc-list :lang=zh

# 查看脚本日志
tail -20 {baseDir}/scripts/*.log

# 检查发布包目录
ls -la ~/.openclaw/workspace/xhs_publish/
```