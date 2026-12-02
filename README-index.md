# 技能市场索引（skill-index 分支）

`schemaVersion: 1` 的技能索引，供 Double Orange「技能中心 → 技能市场 → 添加来源 → 技能索引」读取。

- `index.json`：191 个 GitHub 技能仓库条目
- 每条指向一个公开 GitHub 仓库，安装时由宿主浅克隆
- 索引只做目录，不含技能正文

下线方式：`git push origin --delete skill-index`
