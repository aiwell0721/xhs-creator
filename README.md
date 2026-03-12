# xhs-creator

小红书专业内容创作助手 — 专注于高质量文案、标题、封面图生成，提供完整的发布包准备。

## 📝 功能特点

- **智能标题生成**: 5种不同风格的爆款标题（≤20字符）
- **优质正文创作**: 600-800字朋友聊天式文案
- **AI封面图制作**: 1080x1440竖屏封面，智能配色
- **标准化输出**: 自动创建发布包目录结构
- **多模型支持**: 支持Gemini、OpenAI、即梦AI等生图服务

## 🔄 工作流程

```
用户需求 → xhs-creator (内容创作) → 标准化发布包 → xiaohongshu-skills-main (发布执行)
```

### 发布包结构
```
.openclaw/workspace/xhs_publish/xhs_YYYYMMDD_NNNN/
├── title.txt          # 标题（≤20字符）
├── content.txt        # 正文（≤1000字符）  
├── cover.jpg          # 封面图（1080x1440）
└── publish_guide.md   # 发布说明文档
```

## ⚙️ 环境要求

- **ImageMagick**: `convert` 或 `magick` 命令
- **中文字体**: `fonts-noto-cjk` 或其他中文字体
- **生图API**（可选）: 
  - Google Gemini API Key
  - OpenAI API Key  
  - 腾讯云混元 Secret ID/Key

## 📦 安装

将整个 `xhs-creator` 目录复制到 OpenClaw 的 skills 目录：
```
~/.openclaw/workspace/skills/xhs-creator/
```

## 🤝 协作技能

- **发布执行**: [xiaohongshu-skills-main](https://github.com/autoclaw-cc/xiaohongshu-skills)
- **内容生成**: 本技能专注创作，不包含发布功能

## 📄 许可证

MIT License

## 🙏 致谢

- 基于 OpenClaw AgentSkills 规范开发
- 参考了小红书平台最佳实践
- 配色方案和文案模板经过实际验证