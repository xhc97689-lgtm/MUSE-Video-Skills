# MUSE Video Skills

用一段江边录像的拍法，讲你自己的故事。**旧 DV 回忆录**（`muse-dv-memoir`）会为 MUSE 准备摄影参考、人物与动作、配乐时间和完整的中文提示词。

[下载完整 ZIP](https://github.com/xhc97689-lgtm/MUSE-Video-Skills/archive/refs/heads/main.zip) · [查看 Skill](muse-dv-memoir/SKILL.md) · [摄影说明](muse-dv-memoir/references/cinematography.md)

| 江边挡船 · 27 秒 | 雨后等车 · 18 秒 |
| --- | --- |
| ![她挪了一步，抬起手挡住船](muse-dv-memoir/assets/hands-up.png) | ![她隔着擦开的玻璃笑起来](muse-dv-memoir/assets/bus-glass.png) |
| “我拍船呢。”她就偏要把船挡住。[看完整提示词](muse-dv-memoir/assets/muse-27s.txt) | 她让他看车号，他只顾拍她。[看完整提示词](muse-dv-memoir/assets/muse-18s.txt) |

## 直接用，免安装

1. 下载上方 ZIP，**完整解压**。保留文件夹结构，双击 `muse-dv-memoir/assets/start.html`，用浏览器离线打开。GitHub 的 HTML 文件页只展示源码。
2. 选故事和配乐。默认用随包的《下雨天》，也可以选自己的音频或只保留现场声。
3. 按网页清单把素材添加到同一个 MUSE 会话，核对附件名称，再点「复制 MUSE 提示词」并粘贴到 MUSE。

第一次建议从「江边挡船 → 沿用原片」开始。这个组合只需两份文件。

| 附件 | 随包文件 | 用途 |
| --- | --- | --- |
| `@Video1` | [handheld-21s.mp4](muse-dv-memoir/assets/handheld-21s.mp4) | 21 秒无声摄影样片，参考暗度、对焦和手持晃动 |
| `@Audio1` | [rainy-day.m4a](muse-dv-memoir/assets/rainy-day.m4a) | 《下雨天》原音轨，源录音 1.595 秒对齐画面第一帧 |

选择公交站时，再把 [人物照](muse-dv-memoir/assets/bus-person.png) 和 [动作照](muse-dv-memoir/assets/bus-glass.png) 依次作为 `@Image1` 和 `@Image2`。江边样片只提供拍法，新故事使用公交站的人物和场地。

## 在 Codex 里创作新故事

把这一行发给支持安装 Skill 的 Codex。

```text
请使用 $skill-installer 安装 https://github.com/xhc97689-lgtm/MUSE-Video-Skills/tree/main/muse-dv-memoir
```

也可以把解压得到的整个 `muse-dv-memoir` 文件夹放进 `~/.codex/skills/`。安装后在新会话试一句。

```text
用 $muse-dv-memoir 写一段 27 秒的旧 DV 回忆。换一位成年女主，夏夜在水果摊挑西瓜。沿用江边拍法与默认配乐，给我素材清单、角色图、镜头参考和一段可以直接复制给 MUSE 的中文提示词。
```

## 使用边界

- 离线页在本机运行，切换预设和试听音乐都不需要 API 密钥。它不会上传文件或消耗视频生成额度。
- Skill 负责提示词和素材准备。新人物出图需要可用的图像生成工具，视频生成由你在 MUSE 中完成。附件数量、音画同步和生成效果以实际工具为准。
- 换自己的音乐时默认从音频 0 秒开始。选择「仅现场声」时不上传音乐。使用随包素材发布作品前，请确认使用范围。
