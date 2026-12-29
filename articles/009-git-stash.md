# git stash 正确用法：暂存现场、查看、恢复与 pop 冲突处理

> 改到一半的代码还够不成一个提交，但热修、review、切分支不等人。`git stash` 把工作现场整体打包收进仓库的「抽屉」，让工作区瞬间恢复干净，干完别的事再原样取回。这篇讲清它收什么、不收什么、怎么取，以及 pop 冲突时最容易留隐患的那一步。

## 先说结论

`git stash` 把已跟踪文件的未提交改动（工作区 + 暂存区）存入一个本地栈，工作区立刻恢复干净；`git stash pop` 取回最新一条并删除记录，`git stash apply` 取回但保留记录。两个最容易踩的点：**未跟踪的新文件默认不收**（要加 `-u`）；**pop 遇到冲突时记录不会自动删除**，解决完要手动 `drop`，否则栈里会一直留着一条你以为已经用掉的旧改动。

## 原理

每条 stash 记录本质上是一个特殊的提交：Git 把当前工作区和暂存区的快照各存一份，挂在你所在分支的最新提交之下，再让引用 `refs/stash` 指向它。所以它像提交一样可以 diff、可以查看，却不在任何分支的历史里——`git push` 不带它，`git clone` 拿不到它，它是纯粹的本地便签。

`stash@{0}`、`stash@{1}` 是栈式编号：0 最新，pop 从 0 取。`git stash list` 输出里的 `WIP on main: 4af6731 base` 记录了它保存自哪个分支的哪个提交。

## 动手试一试

以下命令在 Git Bash 中整段粘贴即可（输出在 Git 2.56.1 下实测，哈希每次都不同）：

```bash
mkdir stash-demo && cd stash-demo && git init -b main -q
printf 'line1\nline2\n' > app.txt && git add . && git commit -q -m base

# 改到一半，临时要去处理别的事
echo wip >> app.txt
git stash
# Saved working directory and index state WIP on main: 4af6731 base

git status --short
# （空输出——工作区已恢复干净）

# stash 不是黑盒：能列、也能看内容
git stash list
# stash@{0}: WIP on main: 4af6731 base
git stash show -p
# diff --git a/app.txt b/app.txt
# --- a/app.txt
# +++ b/app.txt
# @@ -1,2 +1,3 @@
#  line1
#  line2
# +wip

# 干完回来，取回现场并删除记录
git stash pop
# ……（中略：modified: app.txt）
# Dropped refs/stash@{0} (7ebbbdf32f4a4d8b21e9cf861b3ce297344bd21d)
git status --short
#  M app.txt

# apply 同样能取回，但保留记录——想在多处试验同一份改动时用它
git stash
git stash apply
git stash list          # stash@{0} 还在
git stash drop          # 确认不要了再手动删
```

未跟踪文件默认不被收走：

```bash
echo new > new.txt      # 还没 add 过的新文件，此时 app.txt 仍有改动
git stash
git status --short
# ?? new.txt            ← tracked 改动被收走，新文件留在原地
git stash pop
git status --short
#  M app.txt
# ?? new.txt

# 想连未跟踪文件一起收，加 -u
git stash -u
git status --short
# （空输出）
git stash pop
git status --short
# ?? new.txt
```

pop 撞上冲突——这是 stash 最需要小心的场景：

```bash
echo wip3 >> app.txt && git stash
echo mainline >> app.txt && git add . && git commit -q -m "main moved"
git stash pop
# Auto-merging app.txt
# CONFLICT (content): Merge conflict in app.txt
# ……
# The stash entry is kept in case you need it again.

cat app.txt
# line1
# line2
# <<<<<<< Updated upstream
# mainline
# =======
# wip3
# >>>>>>> Stashed changes

# 手工裁决后，按普通冲突收尾
printf 'line1\nline2\nmainline\nwip3\n' > app.txt
git add app.txt && git commit -m "resolve stash conflict"
git stash list
# stash@{0}: WIP on main: 4af6731 base   ← 记录还在！
git stash drop
```

## 三个常见的坑

**坑 1：新建的文件以为 stash 会带走。** `git stash` 只收已跟踪文件的改动，未跟踪文件（还没 `git add` 过）原地不动，切分支时它们会一直跟着你。要么先把新文件 `git add` 纳入跟踪再 stash，要么直接 `git stash -u` 连未跟踪文件一起收走。

**坑 2：pop 冲突后以为记录已经用掉了。** 平时 `pop` 会自动删除记录；但一旦冲突，Git 怕你丢数据，会保留记录并明确提示 `The stash entry is kept in case you need it again.`。解决完冲突如果忘了 `git stash drop`，这条旧改动会一直躺在栈里，过几天再 `pop` 就会冒出来一份过时的代码，把新改动搅乱。记住口诀：**冲突 pop，手动收尾**。

**坑 3：把 stash 当备份或同步工具。** stash 记录只存在于本地仓库的 `refs/stash` 里，push 不出去、clone 不进来，`git stash clear` 清空后也不走常规的恢复流程。它的定位是「几小时内的工作现场便签」，不是代码备份——任何超过一天还想要的东西，请提交到分支，让真正的历史去保管。

## 小结

- stash 收已跟踪文件的改动（工作区 + 暂存区），`-u` 连未跟踪文件一起收；pop 取回并删记录，apply 取回但保留。
- stash 记录是本地特有的提交，不随 push / clone 走，只能当临时便签。
- pop 冲突时记录不会自动删，解决后记得 `git stash drop`；重要工作请走分支提交。
