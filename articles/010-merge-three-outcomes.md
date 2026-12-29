# git merge 的三种结果：fast-forward、三方合并与冲突

> 同样一句 git merge，有时一秒完成，有时打印一行 `Merge made by the 'ort' strategy.`，有时甩你一脸 `<<<<<<<`。这不是随机——三种表现对应 merge 的三种结果，由两条分支的分叉形态决定。看懂它们，合并就不再靠猜。

## 先说结论

merge 的结果取决于分叉形态：**目标分支在分叉后没有新提交** → fast-forward，只移动分支指针，不产生新提交；**两边都有新提交** → 三方合并，产生一个有两个父提交的 merge commit；**同一处内容两边都改了** → 冲突，Git 停下来等你裁决。冲突不是事故，而是 Git 在诚实地说「这个决定我不替你做」。

## 原理

Git 合并时先找两条分支的**共同祖先**（merge-base），再看两边各自走了多远：

- 只有 feature 一边有新提交：main 没什么可合的，把指针挪到 feature 尖端即可——这就是 fast-forward，历史仍是一条直线。
- 两边都有新提交：Git 以共同祖先为基准做三方比较（祖先 / 我方 / 对方），各自新增的内容都能自动并进来，最后生成一个**双亲提交**，把两条线缝在一起。
- 同一处内容被两边改成了不同样子：三方比较无法裁决，Git 在文件里写入冲突标记，把决定权交还给你。

## 动手试一试

以下命令在 Git Bash 中整段粘贴即可（输出在 Git 2.56.1 下实测，哈希每次都不同）：

```bash
mkdir merge-demo && cd merge-demo && git init -b main -q
echo base > app.txt && git add . && git commit -q -m base

# 结果一：fast-forward —— feature 分出后 main 没有新提交
git switch -c feature
echo feat > feat.txt && git add . && git commit -q -m "feature work"
git switch main
git merge feature
# Updating 99da3ca..70b1948
# Fast-forward
#  feat.txt | 1 +
#  1 file changed, 1 insertion(+)
#  create mode 100644 feat.txt

# 结果二：三方合并 —— main 也前进了，两条分支分叉
git switch -c feature2
echo f2 > f2.txt && git add . && git commit -q -m "feature2 work"
git switch main
echo more > more.txt && git add . && git commit -q -m "main work2"
git merge feature2
# Merge made by the 'ort' strategy.
#  f2.txt | 1 +
#  1 file changed, 1 insertion(+)
#  create mode 100644 f2.txt

git log --oneline --graph
# *   c6e0715 Merge branch 'feature2'
# |\
# | * 057ea9d feature2 work
# * | 54ae962 main work2
# |/
# * 70b1948 feature work
# * 99da3ca base
```

注意 merge commit 有两个父提交（图上的 `|\` 分叉）——这正是[第 8 篇](008-git-log-usage.md)里 `--graph` 拓扑的来源。

```bash
# 结果三：冲突 —— 两边改了同一个文件的同一处
git switch -c feature3
echo A >> app.txt && git add . && git commit -q -m "feature3 A"
git switch main
echo B >> app.txt && git add . && git commit -q -m "main B"
git merge feature3
# Auto-merging app.txt
# CONFLICT (content): Merge conflict in app.txt
# Automatic merge failed; fix conflicts and then commit the result.

git status --short
# UU app.txt            ← UU = 未合并，两边都改了

cat app.txt
# base
# <<<<<<< HEAD
# B
# =======
# A
# >>>>>>> feature3

# 裁决：编辑文件，删掉标记行，留下你想要的内容
printf 'base\nB\nA\n' > app.txt
git add app.txt
git commit --no-edit    # 直接采用预置的合并信息
# [main a35cabb] Merge branch 'feature3'
```

解决冲突的收尾和普通提交一样：改文件 → `git add` → `git commit`，唯一区别是这个提交有两个父提交。

## 三个常见的坑

**坑 1：解决冲突时图省事 `git add .`。** 冲突文件里可能不止一处标记，也可能你只想好了其中一处。`git add .` 会把所有还带着 `<<<<<<<` 的文件一并标记为「已解决」，让标记被原样提交进历史——实测过一次事故：合并提交里的文件内容是 `<<<<<<< HEAD / m2line / ======= / f2 / >>>>>>> feature2`，代码直接跑不起来。正确做法是逐个文件确认标记删干净再 add，提交前用 `git diff --staged` 扫一眼作为最后防线。

**坑 2：冲突没解决完就想切分支去干别的。** 合并进行到一半时 Git 不允许切换分支，实测报错：

```text
fatal: cannot switch branch while merging
Consider "git merge --quit" or "git worktree add".
```

要么把冲突解决完再提交，要么 `git merge --abort` 放弃这次合并——工作区会回到合并前的状态，实测干净如初。

**坑 3：以为 merge 一定会产生 merge commit。** fast-forward 不产生新提交，历史里查无此次合并。如果团队规范要求「合并」这个动作本身可见地留在历史里（比如 PR 必须显示为一次明确的汇入），加 `--no-ff` 强制生成双亲 merge commit——[第 8 篇](008-git-log-usage.md)的演示里正是用它画出了分叉拓扑。

## 小结

- fast-forward：指针快进，无新提交；三方合并：产生双亲 merge commit；冲突：暂停等待裁决。
- 冲突收尾三步：改掉标记 → `git add` → `git commit`；中途放弃用 `git merge --abort`。
- 想让合并动作留在历史里，用 `--no-ff`。
