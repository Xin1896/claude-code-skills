# Claude Code Skills Collection

我的 Claude Code 自定义技能库，涵盖写作、开发、设计三大类共 **14 个 Skills**。

## 目录结构

```
skills/
├── 📝 写作类 Skills
│   ├── gladwell-narrative/      # Gladwell 式叙事包装
│   ├── hecaitou-essay/          # 和菜头风格杂文
│   ├── paul-graham-contrarian/  # Paul Graham 反共识思维
│   ├── sapolsky-analytical/     # Sapolsky 式因果思辨
│   ├── xiaohongshu-writer/      # 小红书内容写作
│   └── humanizer/               # AI 文本人性化处理
│
├── 💻 开发类 Skills
│   ├── frontend-design/         # 前端界面设计
│   ├── react-expert/            # React 开发专家
│   ├── web-development/         # 全栈 Web 开发
│   └── webapp-testing/          # Web 应用测试 (Playwright)
│
├── 🎨 设计类 Skills
│   └── ui-review/               # UI/UX 审查
│
└── third-party/                 # 第三方安装的技能包
    ├── superpowers/             # 超能力工具包
    ├── ui-ux-pro-max/           # UI/UX Pro Max
    └── vercel-skills/           # Vercel 技能包
```

## 自定义 Skills 详情

### 📝 写作类 (6个)

| Skill | 触发场景 | 说明 |
|-------|---------|------|
| **gladwell-narrative** | 「帮我写得更有意思」「用故事带出观点」 | 把抽象观点包装进引人入胜的故事，用叙事钩子、人物载体、层层揭秘让读者在"读故事"中完成深度思考 |
| **hecaitou-essay** | 「写一篇文章」「帮我写个观点」 | 和菜头/槽边往事风格的中文个人观点杂文，融合无限游戏、科学严谨、主动出击、风险优先的价值观 |
| **paul-graham-contrarian** | 「这个说法真的对吗」「帮我反驳这个观点」 | 拆穿主流认知的错误假设，通过第一性原理找到被集体惯性掩盖的真相，输出反直觉洞见 |
| **sapolsky-analytical** | 「帮我分析一下xxx为什么」「这背后真正的原因是」 | 从多个时间尺度（神经元→激素→童年→文化→进化）同时解析行为和现象，揭示表面解释下更深的机制 |
| **xiaohongshu-writer** | 「写小红书」「帮我排版」「爆款文案」 | 平台原生的小红书帖子写作，严格排版规范（20字标题、emoji分段、分隔线），专业模板支持 |
| **humanizer** | 编辑或审查文本时 | 检测并移除 24 种 AI 写作痕迹（意义膨胀、推销语气、AI词汇、三段式等），让文本更自然 |

### 💻 开发类 (4个)

| Skill | 说明 |
|-------|------|
| **frontend-design** | 创建有辨识度的生产级前端界面，避免千篇一律的"AI风格"，注重排版、配色和创意布局 |
| **react-expert** | 高级 React 模式：Hooks、性能优化、状态架构（Context + Reducer）、组件组合 |
| **web-development** | React 18+、Next.js、TypeScript、Tailwind CSS 全栈开发，含 Server Components、React Query 等现代模式 |
| **webapp-testing** | 使用 Playwright 测试本地 Web 应用，验证 UI、截图、交互测试和无障碍审计 |

### 🎨 设计类 (1个)

| Skill | 说明 |
|-------|------|
| **ui-review** | 全面 UI/UX 审计：视觉层次、可访问性、排版、色彩对比、响应式设计，对标 WCAG 标准 |

## 第三方 Skills (3个)

| Skill | 来源 | 说明 |
|-------|------|------|
| **superpowers** | [GitHub](https://github.com/anthropics/superpowers) | 计划制定、代码审查、TDD、调试、Git Worktree 等高级工作流 |
| **ui-ux-pro-max** | 第三方 | 专业 UI/UX 设计技能包 |
| **vercel-skills** | 第三方 | Vercel 部署和技能发现 |

## 安装方式

将 `skills/` 目录下的技能文件夹复制到 `~/.claude/skills/` 即可使用：

```bash
# 安装单个 skill
cp -r skills/xiaohongshu-writer ~/.claude/skills/

# 安装所有自定义 skills
cp -r skills/gladwell-narrative skills/hecaitou-essay skills/paul-graham-contrarian \
      skills/sapolsky-analytical skills/xiaohongshu-writer skills/humanizer \
      skills/frontend-design skills/react-expert skills/web-development \
      skills/webapp-testing skills/ui-review ~/.claude/skills/
```

## License

Personal use. 第三方 skills 遵循各自的 license。
