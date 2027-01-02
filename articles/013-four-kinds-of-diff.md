# git show 与 git diff：读懂每一次改动的四种 diff

> 每天一篇 Git 实操短文，命令全部实测、直接可用。`git diff` 明明有改动却输出为空？两点、三点分不清？今天把「谁和谁比」一次讲透。

## 先说结论

- `git diff` 家族的全部区别只在一件事：**比较哪两棵快照**。Git 里有三棵树——工作区、暂存区、HEAD，四个常用变体对应四种两两比较。
- 对照表（全部实测，Git 2.56.1）：

| 命令 | 比较对象 |
|---|---|
| `git diff` | 工作区 ↔ 暂存区 |
| `git diff --staged`（`--cached` 同义） | 暂存区 ↔ HEAD |
| `git diff HEAD` | 工作区 ↔ HEAD |
| `git diff A..B` / `A...B` | 提交 ↔ 提交 |

- `git show` 默认 = 最后一次提交的元信息 + 它相对父提交的 diff，即 `git diff HEAD~1 HEAD` 加上作者、日期、说明。
- 未跟踪文件**任何一种 diff 都看不见**——它不在任何快照里。

## 原理：三棵树，谁和谁比

一个文件从改动到提交要经过两道门：先 `add` 进暂存区，再 `commit` 进 HEAD。每道门两侧各有一个快照，两两组合就是日常要看的全部差异：

- 改了还没 `add` 的：工作区比暂存区多出来的东西 → `git diff`；
- `add` 了还没 `commit` 的：暂存区比 HEAD 多出来的东西 → `git diff --staged`；
- 想看「这一轮一共改了啥」：工作区直接比 HEAD → `git diff HEAD`。

`--staged` 和 `--cached` 是同一个选项的两个名字，实测输出完全一致，选顺手的记住一个就行。而两个提交之间的比较不涉及三棵树，纯粹是快照对快照——难点从「比谁」变成了「两点还是三点」，见坑三。

## 动手试一试：一个混合现场，四种输出全对上

先制造一个最典型的现场：一行已修改未暂存、一个新文件已暂存：

```bash
$ echo four >> app.txt
$ echo five > new.txt && git add new.txt
$ git status --short
 M app.txt
A  new.txt
```

状态区两列符号已经剧透了答案。逐个跑 diff：

```bash
$ git diff --stat          # 工作区 ↔ 暂存区
 app.txt | 1 +
 1 file changed, 1 insertion(+)

$ git diff --staged --stat # 暂存区 ↔ HEAD
 new.txt | 1 +
 1 file changed, 1 insertion(+)

$ git diff HEAD --stat     # 工作区 ↔ HEAD
 app.txt | 1 +
 new.txt | 1 +
 2 files changed, 2 insertions(+)
```

三个输出严丝合缝：`git diff` 只看见 `app.txt`（未暂存的那行），`--staged` 只看见 `new.txt`（已暂存的新文件），`HEAD` 是前两者之和。不带 `--stat` 时输出的是同样的 hunk 明细，比如 `git diff` 的正文是：

```diff
@@ -1,3 +1,4 @@
 one
 two
 three
+four
```

`git show` 则是提交级别的「体检报告」，元信息加 diff 一次给全：

```bash
$ git show --stat
commit a826ea5…（作者、日期略）
    second

 new.txt | 1 +
 1 file changed, 1 insertion(+)
```

它比较的是这次提交和它的父提交——`git show HEAD~1` 就看上一次。看任意两个提交之间的完整差异，用 `git diff 老提交 新提交`。

## 三个常见的坑

**坑一：`git diff` 输出为空，不等于没有改动。** 上面现场里，如果你先 `add` 再习惯性敲 `git diff`，会得到一片空白——因为所有改动都进了暂存区，工作区和暂存区「一样」。此时 `git status` 依然显示 `A  new.txt`。口诀：空 diff 先想暂存区，用 `git diff --staged` 或 `git status` 复核，别急着下「改动丢了」的结论。

**坑二：未跟踪文件在 diff 里是隐身的。** 现场里再新建一个文件：

```bash
$ echo ghost > ghost.txt
$ git diff HEAD --stat     # ghost.txt 不出现
 app.txt | 1 +
 new.txt | 1 +
```

`git diff`、`--staged`、`HEAD` 全都看不见它。原因很本质：diff 是快照之间的比较，而 ghost.txt 不在任何快照里。所以「新文件为什么 diff 里没有」不是 bug——先 `git add`，它才会进入暂存区这个比较对象，进而被 `git diff HEAD` 看到。

**坑三：两点与三点，一个是尖端对尖端，一个是从分叉点看。** 从 main 分出 feat 后两边各提交一笔，实测：

```bash
$ git diff main..feat --stat   # 尖端 ↔ 尖端
 f.txt | 1 +
 m.txt | 1 -          # main 独有的文件，在 feat 的视角里是“被删了”
 2 files changed, 1 insertion(+), 1 deletion(-)

$ git diff main...feat --stat  # 分叉点 ↔ feat 尖端
 f.txt | 1 +
 1 file changed, 1 insertion(+)
```

两点回答「两个分支尖端现在差多少」，对方独有的东西会显示成删除；三点回答「feat 从分叉之后自己做了什么」，正是 review 一个分支时想看的内容——GitHub PR 页面用的就是三点语义。另外单参数 `git diff feat` 是「工作区 ↔ feat 尖端」，工作区干净时才约等于两点。

## 小结

- 三棵树（工作区/暂存区/HEAD）两两组合出四种 diff：裸 `diff`、`--staged`、`HEAD`、提交对提交；`git show` = 末次提交对父提交。
- 空 diff ≠ 没改动，可能全在暂存区；未跟踪文件不进任何快照，任何 diff 都看不见，先 `add` 再说。
- 两点是尖端对尖端，三点是从分叉点看单侧改动，PR 用三点；`--staged` 与 `--cached` 同义，挑一个用到底。
