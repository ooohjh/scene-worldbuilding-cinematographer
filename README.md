# 场景搭建与运镜师

**Scene Worldbuilding Cinematographer** 是一个面向剧本、影视创作、虚拟制片、AI 图像/视频生成和 3D 场景设计的 Hermes Agent Skill。

它将剧本文字转化为可视化、可拍摄、可搭建的场景方案，融合：

- 专业美术指导与场景搭建
- 地编、空间层次与疏密关系
- 道具陈列和环境叙事
- 光源、灯光、阴影与反射逻辑
- 风、雨、雪、雾、烟、火、水和蒸汽
- 物理、材质与化学反应约束
- 人物与环境的空间、视线和权力关系
- 远景、全景、中景、近景、特写等镜头设计
- 广角、标准、中长焦、长焦、微距等焦段选择
- 推、拉、摇、移、跟、环绕、升降、手持和稳定器运镜
- 跨镜头的空间、光线、天气、动作与道具连续性

## 适用场景

- 从剧本设计完整场景美术方案
- 为一个场景生成多景别、多焦段镜头表
- 为每个镜头设计可执行的运镜路径
- 补全剧本中缺失的场景信息
- 设计写实、历史、科幻、奇幻、恐怖、黑色电影、赛博朋克和东方意境场景
- 制作 Scene Bible、Shot List、分镜前置方案和 AI 生成提示基础

## 安装

将本目录复制到 Hermes Agent 的用户 Skill 目录：

```text
Windows:
C:\Users\<用户名>\AppData\Local\hermes\skills\creative\scene-worldbuilding-cinematographer

macOS/Linux:
~/.hermes/skills/creative/scene-worldbuilding-cinematographer
```

也可以使用 Hermes 的 Skill 安装命令安装 GitHub 上的 `SKILL.md` 地址：

```bash
hermes skills install https://raw.githubusercontent.com/<owner>/scene-worldbuilding-cinematographer/main/SKILL.md
```

安装后重新加载 Skill：

```text
/reload-skills
/skill scene-worldbuilding-cinematographer
```

## 使用示例

```text
请使用 scene-worldbuilding-cinematographer，为下面的剧本设计一个完整场景。
要求包含：场景搭建、空间分区、疏密关系、道具陈列、光源和灯光、自然现象、人物与环境关系、8 个不同景别的镜头，以及每个镜头的运镜建议。

[粘贴剧本]
```

默认输出标准模式，包含完整场景设计、8—12 个镜头和连续性要点。涉及实际拍摄、3D、虚拟制片或 AI 视频时，默认使用制作模式。

## 输出模式

| 模式 | 输出内容 |
|---|---|
| 快速模式 | 场景定位、空间气质、关键美术、3—5 个镜头、简要运镜 |
| 标准模式 | 场景搭建、空间分区、灯光、道具、人物关系、8—12 个镜头、连续性检查 |
| 制作模式 | Scene Bible、精确布局、人物动线、灯光来源、物理逻辑、完整镜头表、声音、特效和制作风险 |

## 目录结构

```text
scene-worldbuilding-cinematographer/
├── SKILL.md
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── FEISHU.md
├── references/
│   ├── scene-analysis-framework.md
│   ├── spatial-layout-and-density.md
│   ├── lighting-and-shadow-logic.md
│   ├── physics-weather-and-materials.md
│   ├── cinematography-shot-types.md
│   ├── camera-movement-library.md
│   ├── character-environment-relationship.md
│   ├── prop-and-set-dressing.md
│   ├── visual-style-adaptation.md
│   └── continuity-checklist.md
└── templates/
    ├── scene-bible-template.md
    └── shot-list-template.md
```

## 设计原则

1. 剧本事实优先于风格强化。
2. 先建立空间，再设计镜头。
3. 所有补全内容都标注来源性质。
4. 每个镜头都必须有明确叙事功能。
5. 光、风、水、火、烟、材质和化学变化必须符合条件。
6. 人物必须与环境产生真实的空间和行动关系。
7. 连续性检查优先于装饰性细节。

## 许可证

本项目采用 [MIT License](LICENSE)。

## 相关链接

- Hermes Agent: https://github.com/NousResearch/hermes-agent
- Hermes Agent 文档: https://hermes-agent.nousresearch.com/docs
