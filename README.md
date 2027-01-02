# 每日 Git · daily-git

每天中午 12:00 发布一篇高质量 Git 知识文章：讲清一个概念、给一段可以直接复制的命令、指出最常见的坑。

由自动化流水线维护：选题 → 撰写 → 自查 → 提交 → 推送，全程无需人工干预。

## 你将看到什么

- **原理**：不只背命令，讲清楚 Git 内部到底发生了什么
- **命令示例**：每篇都有可复制的命令块和预期输出
- **避坑指南**：真实场景中高频翻车点及正确姿势

适合：正在系统学习 Git 的开发者、想查漏补缺的日常使用者。

## 文章目录

| 期数 | 日期 | 标题 |
| --- | --- | --- |
| #001 | 2026-12-19 | [Git 三大区域与文件状态：搞懂 add、commit 到底发生了什么](articles/001-git-three-areas.md) |
| #002 | 2026-12-20 | [`.git` 目录里到底有什么：objects、refs、HEAD 逐个看](articles/002-inside-git-directory.md) |
| #003 | 2026-12-21 | [三种对象 blob、tree、commit 是什么关系：一次提交的解剖](articles/003-blob-tree-commit.md) |
| #004 | 2026-12-23 | [内容寻址与 SHA-1：为什么 Git 几乎不会弄丢你的代码](articles/004-content-addressing-sha1.md) |
| #005 | 2026-12-24 | [引用 refs 与 HEAD 的本质：分支只是一个 41 字节的文件](articles/005-refs-and-head.md) |
| #006 | 2026-12-25 | [`.gitignore` 的正确写法：目录、通配符、取反与已跟踪文件的坑](articles/006-gitignore-patterns.md) |
| #007 | 2026-12-26 | [detached HEAD 是什么：什么时候会遇到、怎么安全离开](articles/007-detached-head.md) |
| #008 | 2026-12-27 | [git log 的实用姿势：--oneline / --graph / --grep / -S 各能解决什么问题](articles/008-git-log-usage.md) |
| #009 | 2026-12-28 | [git stash 正确用法：暂存现场、查看、恢复与 pop 冲突处理](articles/009-git-stash.md) |
| #010 | 2026-12-29 | [git merge 的三种结果：fast-forward、三方合并与冲突](articles/010-merge-three-outcomes.md) |
| #011 | 2026-12-30 | [git commit --amend：修改最后一次提交的正确姿势与危险边界](articles/011-commit-amend.md) |
| #012 | 2026-12-31 | [git alias：把长命令变成肌肉记忆（含 10 个实用别名）](articles/012-git-alias.md) |
| #013 | 2027-01-02 | [git show 与 git diff：读懂每一次改动的四种 diff](articles/013-four-kinds-of-diff.md) |

## 订阅方式

点击右上角 **Watch → All Activity**，每篇新文章都会通知你；或者直接 Star 收藏，每天中午来看新的一篇。

## 维护说明

- 选题清单见 [TOPICS.md](TOPICS.md)，发布进度见 [progress.json](progress.json)
- 文章结构模板见 [TEMPLATE.md](TEMPLATE.md)
- 本仓库内容遵循 CC BY-SA 4.0，欢迎引用与分享（注明出处）
