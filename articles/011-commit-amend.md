# git commit --amend：修改最后一次提交的正确姿势与危险边界

> 提交完才发现信息里有个错别字，或者漏了一个文件——很多人的反应是再补一条「fix typo」「add missed file」，让历史越来越乱。其实 Git 为这种情况准备了专用工具：`git commit --amend`。它能在最后一次提交尚未推送的前提下，把这条提交改到满意为止。

## 先说结论

`git commit --amend` 不是修改旧提交，而是**用一个新的提交替换最后一次提交**：Git 新建一个提交，父提交与原来相同，内容取自当前暂存区，提交信息取自 `-m` 参数或编辑器，然后把分支指针挪到新提交上。

两条使用边界：

1. **还没推送的提交，随便 amend。** 改信息、补文件、修笔误都是安全操作，历史里始终只有一条干净的提交。
2. **已经推送的提交，默认不要 amend。** amend 会改变提交哈希，再推送会被远程拒绝；强行覆盖会给协作者制造真实的麻烦。

## 原理：提交不可变，能变的只有指针

第 4 期讲过，每个提交对象一经创建就不可修改。`--amend` 做的是一套「重建 + 换指针」的组合动作：

1. 读取当前暂存区，生成新的目录树；
2. 以**上一条提交的父提交**为父，创建一个全新的提交对象；
3. 把当前分支指针从旧提交挪到新提交上。

旧提交从此没有分支指向它，变成悬空提交，稍后会被垃圾回收清掉——不过 `git reflog` 里仍能找到它，这就是后悔药的来源。

两个可以亲自验证的证据。其一，amend 前后父提交哈希完全相同（提交哈希每次都会变，你机器上的值必然不同）：

```
215a7ce5fc8701eeb449da310c6a09676b9f68fd   amend 后的提交
701014d3406fedfaea89e592ae1b6a179f184023   两者共同的父提交
```

其二，执行 `git log -1 --format="author: %ad%ncommit: %cd"`，会看到作者日期保留 amend 前的原值，而提交日期更新为 amend 发生的时刻——新提交确实是刚刚创建的，但 Git 替你保留了原作者与原始时间。

## 动手试一试

场景一：提交信息写错了。

```bash
echo two >> app.txt
git add app.txt
git commit -m "ad app"            # 手滑打错了
git log --oneline                 # 5391985 ad app
git commit --amend -m "add feature: two lines"
git log --oneline                 # 信息已修正，仍是 2 条提交
```

注意 `git log` 的条数没有变化——amend 是替换而不是追加，这是它与「再提交一次」的本质区别。

场景二：漏了一个文件。

```bash
echo lib > lib.txt
git add lib.txt
git commit --amend --no-edit      # --no-edit 表示沿用原提交信息
git show --stat HEAD
```

`git show --stat` 显示最后一条提交同时包含 app.txt 和 lib.txt，合计 `2 files changed, 2 insertions(+)`——漏掉的文件已经并入，历史依然只有一条。

场景三（可选）：amend 前后分别执行 `git rev-parse HEAD HEAD~1`，会发现 HEAD 变了、`HEAD~1` 没变，正好印证上文原理。

## 三个常见的坑

### 坑 1：amend 已经推送的提交

```bash
git push                          # third 已成功推送：f6bd1ff..fd02bf7
git commit --amend -m "third: hotfix included"
git push
```

第二条 push 会被直接拒绝：

```
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'D:/work/remote-sim'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
```

远程默认只接受 fast-forward（历史只往前长），而 amend 改写了已推送的历史，自然被拒。这个报错是保护机制：如果同事已经拉取了旧提交，强行覆盖会让他们的本地仓库出现分叉。唯一可以覆盖的情形是**确认没有任何人基于旧提交工作**（比如这是你一个人的 feature 分支），此时用 `git push --force-with-lease` 代替普通 push；多人共用的 main 分支，请把 amend 严格限定在推送之前。

### 坑 2：只想改信息，暂存区里的半成品却被卷了进去

amend 新提交的内容 = 原提交 + **当前暂存区**。改信息时如果暂存区不是空的，里面的东西会一起进提交：

```bash
echo half-done > draft.txt
git add draft.txt                 # 半成品先暂存了
git commit --amend -m "third: hotfix included"   # 本意只想改信息
git show --stat HEAD
```

输出里 draft.txt 赫然在列：`2 files changed`（app.txt + draft.txt），一个没写完的文件就这样混进了正式提交。规避方法很简单：amend 之前先 `git status` 看一眼，确认暂存区里只有你想并入的内容。

### 坑 3：把本该独立的改动顺手 amend 进上一条

把一个新功能的改动 amend 进几分钟前的提交，看似省了一条记录，代价有两层：这条提交的主题变得混杂，review 和回滚都无法单独对待；提交哈希同时改变，所有引用旧哈希的地方——CI 记录、PR 讨论、同事本地的分支——全部失配。判断标准只有一条：**这个改动是不是上一条提交的补丁**。是（错别字、漏文件）就 amend；不是（新功能、独立修复）就老老实实 `git commit` 新开一条。

## 小结

- `--amend` = 新建同父提交替换最后一次提交：`log` 条数不变、哈希必变、父提交不变。
- 三大用途：改提交信息（配 `-m`）、补漏文件（配 `--no-edit`）、修最后的笔误。
- 暂存区是 amend 的原料仓：amend 前先 `git status`，别让半成品搭车。
- 铁律：未推送随便改；已推送不 amend，除非确认无人协作并使用 `--force-with-lease`。
- 被 amend 掉的旧提交可从 `git reflog` 找回，真的手滑了有后悔药。
