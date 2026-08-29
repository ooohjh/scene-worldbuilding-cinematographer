# 贡献指南

感谢参与 `scene-worldbuilding-cinematographer`。

## 提交内容

欢迎提交：

- 场景分析和地编方法
- 灯光、物理和材质逻辑补充
- 镜头类型和运镜案例
- 新的视觉风格适配规则
- 模板改进
- 错误修复和文档改进

## 修改原则

- 保持内容可执行，避免只增加形容词。
- 不用未经说明的风格偏好覆盖剧本事实。
- 区分现实逻辑、影视夸张和超自然规则。
- 任何新增规则都应说明适用条件。
- 保持 Markdown 文件使用 UTF-8 和清晰的标题层级。
- 修改后检查 README、SKILL.md 和相关 reference 是否一致。

## 提交步骤

```bash
git clone https://github.com/<owner>/scene-worldbuilding-cinematographer.git
cd scene-worldbuilding-cinematographer
git checkout -b docs/your-change
# 编辑文件
git diff --check
git add .
git commit -m "docs: describe your change"
git push -u origin docs/your-change
```

然后创建 Pull Request，并说明：

- 修改了什么
- 为什么需要修改
- 是否影响 Skill 的输出结构
- 如何验证
