# Git 三大区域与文件状态：搞懂 add、commit 到底发生了什么

> 几乎所有「Git 怎么撤销」的问题，根源都是没分清三大区域。这一篇把它们一次讲透，读完你会确切知道 `add` 和 `commit` 每一步在干什么。

## 先说结论

Git 把你的项目分成三个区域：

1. **工作区（Working Directory）**：你正在编辑的文件
2. **暂存区（Staging Area / Index）**：下次提交将要包含的内容清单
3. **版本库（Repository）**：`.git` 目录里永久保存的提交历史

`git add` 是工作区 → 暂存区的「装箱」，`git commit` 是暂存区 → 版本库的「封箱」。理解了这两步，后面所有撤销、回退操作都不再玄学。

## 原理

三个区域的关系像一条流水线：

```
 工作区            暂存区 (Index)         版本库 (.git)
┌─────────┐ add  ┌──────────────┐ commit ┌─────────────┐
│ 你改的文件 │ ───→ │ 下次要提交的快照 │ ───→  │ 永久历史      │
└─────────┘      └──────────────┘        └─────────────┘
     ↑  git restore（丢弃改动）   ←  git restore --staged（撤出装箱）
```

关键认知：**`git add` 装进去的是「当时的文件快照」，不是文件本身**。装箱之后你再改文件，暂存区里仍然是旧版本——这个特性正是下面第一个坑的来源。

每个文件在任意时刻处于四种状态之一：

| 状态 | 含义 | `git status` 里的样子 |
| --- | --- | --- |
| Untracked | 新文件，Git 还不认识 | `Untracked files:` |
| Modified | 已跟踪文件被改动，未装箱 | `Changes not staged for commit:` |
| Staged | 已装箱，等待提交 | `Changes to be committed:` |
| Unmodified | 与上次提交一致 | 不显示（干净） |

## 动手试一试

在任意仓库里跑一遍（注释即预期现象）：

```bash
echo "v1" > demo.txt        # 新建文件
git status                   # demo.txt 出现在 Untracked files
git add demo.txt             # 装箱：快照 v1 进入暂存区
echo "v2" >> demo.txt        # 装箱之后又改了一行
git status                   # 注意：demo.txt 同时出现在两处！
git diff demo.txt            # 工作区 vs 暂存区：多出 v2
git diff --staged demo.txt   # 暂存区 vs 上次提交：只有 v1
git commit -m "add demo"     # 提交的是 v1，不是 v2！
git status                   # demo.txt 仍在 Changes not staged
```

最后一步就是验证：commit 只封箱，不管工作区里更晚的修改。补一句 `git add demo.txt && git commit --amend --no-edit` 就能把 v2 补进刚才的提交。

## 三个常见的坑

**坑一：改了代码，commit 完却发现没提交上。**
现象：`git status` 里还躺着 `Changes not staged for commit`。
原因：只跑了 `commit` 没跑 `add`（或改动的文件从未装箱）。记住口诀：**commit 只看暂存区，永远不看工作区**。

**坑二：add 之后又改了文件，以为提交的是最新版。**
如上面的实验，提交的是装箱那一刻的快照。提交前用 `git status` 检查：只要一个文件同时出现在 `to be committed` 和 `not staged` 两处，就说明装箱后又被改过，需要重新 `add`。

**坑三：想撤销 `add`，随手 `git reset --hard`，未提交的代码全没了。**
`--hard` 会把工作区一起重置。正确姿势是分层撤销：

```bash
git restore --staged demo.txt   # 只撤装箱：文件内容原封不动
git restore demo.txt            # 再丢弃工作区改动（危险，先确认不要了）
```

## 小结

- 三个区域：工作区 →（`add`）→ 暂存区 →（`commit`）→ 版本库
- `add` 提交的是快照，装箱后再改动不会自动进入提交
- 撤销 `add` 用 `git restore --staged`，别用 `--hard` 一把梭

下一篇：`.git` 目录里到底有什么——拆开看看 objects、refs 和 HEAD。
