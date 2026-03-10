# xiaohongshu-writer

小红书 post editor skill for Claude Code.

## What it does

Takes raw content and outputs a platform-native 小红书 post. Handles:

1. **Title editing** - 20 char limit, keyword placement, emoji + pipe formula
2. **Text formatting** - Dividers, emoji bullets, code blocks, tables
3. **Writing quality** - Conciseness, rhythm, AI pattern removal, tone
4. **Templates** - Market commentary, educational/干货, chart replay

## Usage

```
/xiaohongshu-writer [file path or raw text]
```

## Examples

```
/xiaohongshu-writer /path/to/draft.md
/xiaohongshu-writer (then paste text)
```

## Output

Saves edited post to both Obsidian vaults:
- `~/Obsidian/Obsidian/09-小红书/`
- `~/Cloud Obsidian/Cloud Obsidian/09-小红书/`
