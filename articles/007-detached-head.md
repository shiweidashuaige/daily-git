# detached HEAD 是什么：什么时候会遇到、怎么安全离开

> `git status` 里突然出现一行 `HEAD detached at 632fda6`，分支名不见了——很多人第一反应是「仓库坏了」。其实这不是故障，是 Git 在如实报告：你正站在某个历史提交上，而不是任何分支的尖端。这篇讲清它什么时候出现、为什么危险、以及离开的三条安全路线。

## 先说结论

detached HEAD 指 HEAD 不再指向分支，而是直接指向某个提交。**只是浏览历史完全安全**；危险在于此时提交：新提交不属于任何分支，直接切走就会「失联」（好在 reflog 能兜底）。离开只有三条路，都简单：`git switch -` 回到之前的分支；`git switch -c 新分支名` 把当前工作带走；已经切走了就用 `git branch 名字 哈希` 事后认领。

## 原理

上一篇讲过，HEAD 平时是一个符号引用，内容是 `ref: refs/heads/main`——它指向分支，分支再指向提交。执行 `git checkout <提交哈希>`（或 `git checkout <tag>`）时，Git 把 HEAD 直接改写成那个提交的哈希，没有任何分支指向这里，这就是 detached 状态。

此时提交会产生一个父链挂在历史提交上的新节点，但 `main` 等分支的尖端纹丝不动。这个提交不属于任何分支——它唯一的「户口」是 reflog。

## 动手试一试

以下命令在 Git Bash 中整段粘贴即可（输出在 Git 2.56.1 下实测，哈希每次都不同）：

```bash
mkdir detach-demo && cd detach-demo && git init -b main -q
echo one > a.txt && git add . && git commit -q -m c1
echo two >> a.txt && git add . && git commit -q -m c2

# 站到历史提交上：进入 detached HEAD
git checkout HEAD~1
# Note: switching to 'HEAD~1'.
#
# You are in 'detached HEAD' state. You can look around, make experimental
# changes and commit them, and you can discard any commits you make in this
# state without impacting any branches by switching back to a branch.
# ……（中略：建议用 git switch -c 新建分支，或 git switch - 返回）
# HEAD is now at 632fda6 c1

# 证据一：HEAD 里直接是哈希，不再是 ref: refs/heads/main
cat .git/HEAD
# 632fda6733beadd38cb05bc17374f742ef89e999

# 证据二：HEAD 已经不是符号引用
git symbolic-ref HEAD
# fatal: ref HEAD is not a symbolic ref

# detached 状态下提交：这个提交不属于任何分支
echo three >> a.txt && git add . && git commit -q -m "c3 on detached"
git log --oneline -1
# 47f7d28 c3 on detached

# 直接切回 main：Git 明确警告有提交会被留下
git switch main
# Warning: you are leaving 1 commit behind, not connected to
# any of your branches:
#
#   47f7d28 c3 on detached
#
# If you want to keep it by creating a new branch, this may be a good time
# to do so with:
#
#  git branch <new-branch-name> 47f7d28
#
# Switched to branch 'main'

# 按警告里的命令认领：建一个分支指过去，提交就回来了
git branch rescue 47f7d28
git log --oneline -1 rescue
# 47f7d28 c3 on detached
```

注意警告给出的命令就是 `git branch <新分支名> <哈希>`——Git 自己把认领路线写在了警告里。

## 三个常见的坑

**坑 1：detached 状态下提交，然后顺手切走。** 这是最常见的丢失场景：切回分支时提交被留下，`git log` 里再也看不到它。预防比补救容易——切到旧提交之前就想好出口：打算改动就直接 `git switch -c 临时分支`（分支的创建是零成本的），想回去就记住 `git switch -`。真已经切走了，用警告里的命令，或 `git reflog` 找到那个提交的哈希再 `git branch` 认领。

**坑 2：把 checkout 的两副面孔搞混。** `git checkout` 既能切提交/分支，又能还原文件（`git checkout -- a.txt` 会丢弃 a.txt 的未提交修改），一个词管两件事是历史上无数误操作的来源。Git 2.23 之后请用新命令分工：`git switch` 专职切分支和提交，`git restore` 专职还原文件，语义不再打架。

**坑 3：看到 detached 就慌，随手 reset 试图「修好」。** detached 是正常状态，看历史、跑老版本、排查问题都要用它。此时执行 `git reset --hard` 不会「修好」任何东西，只会让 HEAD 再挪一个位置，制造更多无锚点的提交。正确动作永远是先 `git status`、`git log --oneline -3` 看清自己站在哪，再从三条离开路线里选一条。

## 小结

- detached HEAD = HEAD 直接指向提交而不是分支；浏览安全，提交会变成无分支的孤儿。
- 三条安全离开路：`git switch -` 回上一分支；`git switch -c 新分支` 带走工作；`git branch 名字 哈希` 事后认领（哈希在警告信息或 reflog 里）。
- 日常用 `git switch` 切换、`git restore` 还原，让 checkout 退休。
