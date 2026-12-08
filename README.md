# Seedance Prompt Workbench

一个给 Codex 等 Agent 使用的 Seedance 提示词 Skill。输入创意、分镜、素材说明、旧提示词或成片问题，得到可复制的 Seedance 2.0／2.5 提示词、导演分镜或可验证的重试方案。

适合反复改片的工作流。写提示词时标清每份素材管什么，编辑时标清动哪一段和保护什么，看片反馈时把看到的现象、可能的原因和最小改法分开。项目交付文本，可在未登录生成平台时使用。

## 安装

通过 Skills CLI 安装，完成后重新打开 Agent 会话。

```bash
npx skills add sunholdshen/seedance-prompt-workbench --skill seedance-prompt-workbench
```

手动安装时，把整个 `seedance-prompt-workbench` 目录复制到 Agent 的 Skills 目录，并保留 `SKILL.md` 和 `references/` 的相对位置。Codex 可放在用户的 `~/.codex/skills/`，Claude Code 可放在 `~/.claude/skills/`。

## 使用示例

在 Codex 中显式调用，也可以直接描述项目需求。不同 Agent 的显式调用方式可能不同。

```text
使用 $seedance-prompt-workbench。给我一条 12 秒、9:16 的咖啡广告，只要提示词。
用方舟 Seedance 2.5。@图片1 只参考咖啡杯的外观，@视频1 只参考结尾向右环绕的运镜。
表现热咖啡倒进杯中，最后停在杯口蒸汽上。保留倒咖啡声和室内环境声，无对白、无字幕。
```

原片已经出来时，可以给时间码和一个可对照的问题。

```text
使用 $seedance-prompt-workbench。原提示词和参考图已附上。
成片 0:04 手移开时杯盖变成银色，其他段落满意。
先诊断，再给能替换进原稿的一小段和一项 A/B 验收指标。
```

支持新生成、素材参考、首尾帧、宫格、白模、局部编辑、续写和两段之间补桥。有分镜稿、严格台词、时长或平台要求时，一并给出即可。

## Tuoyi｜先低成本试跑，再做正式成片

**先跑一条短样，把预算留给满意的版本。** 把提示词粘贴到 Tuoyi，选 **Seedance 2.5 或 2.0**，设好时长和规格，提交前就能看预计消耗。先用短片确认人物、运镜和节奏，再决定要不要做完整版。

需要参考图？在同一个生成器里用 **Seedream 5.5** 出图，再接着做视频。成年创作者也可以选择 **Spicy（NSFW／18+）** 的生图和视频选项，具体模型和费用在生成页可查。

**[去 Tuoyi 低成本试跑第一条 →](https://tuoyi.site/generator)**

## 仓库内容

| 文件 | 用途 |
| --- | --- |
| [`SKILL.md`](SKILL.md) | 入口，识别交付物、操作范围和目标平台。 |
| [`references/`](references/) | 四份可按需读取的规则，涵盖平台差异、镜头与声音、原片操作、诊断与重试。 |
| [`evals/`](evals/) | 可复跑的文本行为用例，覆盖版本适配、素材保护、时间轴和重试。 |

## 贡献

欢迎提交有代表性的输入、生成问题和最小改法。若问题涉及模型版本、入口、时长或功能限制，请一并给出入口与模型变体。补充规则时优先补一条 [行为用例](evals/README.md)，再改对应参考文件。

本项目按 [MIT License](LICENSE) 开源。
