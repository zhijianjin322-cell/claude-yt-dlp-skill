---
name: yt-dlp-download
version: 1.0
description: 用yt-dlp从YouTube搜索并下载视频素材。Use when 用户说"下载视频""yt-dlp""下素材""B-roll下载""油管下载""YouTube下载""帮我下""搜视频""视频素材"或提到从YouTube获取视频素材。
---

# yt-dlp YouTube 视频下载

用 yt-dlp 搜索 YouTube + 下载视频。专注一件事：把 YouTube 上的视频素材拉到本地。

## 核心理念

不换平台。bot 检测就加 cookie，时长太长就加 filter，参数不对就调参数——修到底，不绕路。

## 工作流

### 1. 确认参数

从用户输入提取：搜索关键词（必填）、下载数量（默认2）、保存路径（必填）、时长限制（默认180秒）、清晰度上限（默认1080p）。没给全就用默认值。

### 2. 搜索 + 下载

```bash
yt-dlp \
  --no-playlist \
  --cookies-from-browser chrome \
  --match-filter "duration < {时长}" \
  -f "best[height<={清晰度}][ext=mp4]/best[height<={清晰度}]/best" \
  -o "{路径}/%(title).100s.%(ext)s" \
  --sleep-requests 2 \
  --no-overwrites \
  "ytsearch{数量}:{关键词}"
```

### 3. 验证

检查目录有无 mp4 文件。空文件夹 → 进入失败处理。

## 失败处理

| 触发条件 | 修复 | 兜底 |
|---------|------|------|
| `Sign in to confirm you're not a bot` | `--cookies-from-browser chrome` | 确认 Chrome 已登录 YouTube |
| 选项不存在 | `pip install -U yt-dlp` | 去掉对应选项重试 |
| 搜索无结果 | 换更简单的英文关键词 | 让用户给 URL |
| 下载超时 | `--socket-timeout 30 --retries 5` | 降到1个 |
| 0 字节文件 | 删除空文件，降 720p 重试 | 跳过 |

## 操作规则

- 下载间隔 ≥3 秒
- 先 `mkdir -p` 再下载
- 下载完报告：成功/失败数、总大小、保存路径
- **不换平台。修参数，不换方案。**

## 反模式

❌ "YouTube bot 检测了，换 Pexels 吧"
✅ "加 --cookies-from-browser chrome 重试"

## 输出格式

```
[yt-dlp] {搜索词}
  OK: 01_xxx.mp4 (53M)
  OK: 02_xxx.mp4 (41M)
>> 2/2 | 94M | d:\output\broll\
```
