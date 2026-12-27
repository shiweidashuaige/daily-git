# git log 的实用姿势：--oneline / --graph / --grep / -S 各能解决什么问题

> 提交历史是仓库最完整的记忆，但默认的 `git log` 输出又长又密，很多人的使用就止于滚屏和按 q 退出。这篇把四个最常用的旗标放回它们本来的位置：每一种「我想找……」的念头，都对应其中一个。

## 先说结论

- 嫌输出长：`--oneline`，一行一个提交。
- 想看清分支怎么分、怎么合：`--graph`。
- 「我记得有次提交说过这件事」：`--grep="关键词"`，按提交信息搜，支持正则。
- 「这行代码哪来的、什么时候没的」：`-S "字符串"`，按内容变化搜，俗称 pickaxe。

另外记住：终端里 `git log` 会进入分页器，按 q 退出；写在脚本里用 `git --no-pager log`。

## 原理

`git log` 的本质是遍历提交图再套过滤器——从 HEAD 沿着 commit 对象的父子关系往回走（对象之间的关系见[第三篇](003-blob-tree-commit.md)）。`--graph` 只是把遍历经过的分支合流画成竖线和拐角；`--grep` 和 `-S` 的区别在搜索对象：前者搜的是提交信息（你自己写的 message），后者搜的是补丁内容——某个字符串的出现次数在这笔提交前后发生了变化，就算命中，出现和消失各算一次。merge 提交有多个父节点，`--graph` 画出的分叉正是落在这里；遍历按提交时间从新到旧，所以最新的提交总在最上面。

## 动手试一试

以下命令在 Git Bash 中整段粘贴即可（输出在 Git 2.56.1 下实测，哈希每次都不同）：

```bash
mkdir log-demo && cd log-demo && git init -b main -q
echo init > app.txt && git add . && git commit -q -m "chore: 初始化项目"
echo login >> app.txt && git add . && git commit -q -m "feat: 用户登录"
echo "pw=123456" > secret.txt && git add . && git commit -q -m "chore: 添加配置"
echo "fix null" >> app.txt && git add . && git commit -q -m "fix: 修复登录空指针"
git switch -c feature
echo darkmode >> app.txt && git add . && git commit -q -m "feat: 深色模式"
git switch main
git merge --no-ff feature -m "merge: 合并深色模式"
echo api >> app.txt && git add . && git commit -q -m "docs: 更新接口文档"

# 一行一个提交，并把分支合流画出来
git log --oneline --graph
# * aba2167 docs: 更新接口文档
# *   9662ac0 merge: 合并深色模式
# |\
# | * b5a55b4 feat: 深色模式
# |/
# * d11f11a fix: 修复登录空指针
# * 3f329d1 chore: 添加配置
# * 515d796 feat: 用户登录
# * 3f0a80d chore: 初始化项目

# 按提交信息搜（支持正则）
git log --oneline --grep="fix"
# d11f11a fix: 修复登录空指针

# 按「字符串出现次数是否变化」搜：谁引入、谁删掉了这段内容
git log --oneline -S "pw=123456"
# 3f329d1 chore: 添加配置

# 顺带看看最近一次提交动了哪些文件
git log --oneline --stat -1
# aba2167 docs: 更新接口文档
#  app.txt | 1 +
#  1 file changed, 1 insertion(+)
```

读一读这张图：最新一笔 docs 在 main 上；merge 提交有两个父节点，竖线在这里分叉——feature 分支的「深色模式」从 fix 那一笔之后分出去，又在 merge 处汇回主线。这种拓扑靠肉眼翻默认输出很难看清，`--graph` 一眼便知。

## 三个常见的坑

**坑 1：被分页器困住。** 终端里 `git log` 默认进 less：方向键滚动、`/` 搜索、按 `q` 退出——不知道规则的人会以为终端卡死。脚本和 CI 里直接 `git --no-pager log`，或一劳永逸 `git config --global core.pager "less -FRX"`（输出不足一屏时不进分页器）。

**坑 2：多个 `--grep` 默认是「或」。`--grep="fix" --grep="docs"` 返回满足任意一个的提交（实测两条都出现）；想「同时满足所有条件」要加 `--all-match`（实测加后为空）。而 `--author`、`--committer` 与 `--grep` 之间天生是「与」，混用时别指望它们并联扩大搜索范围。

**坑 3：`-S` 搜不到不等于内容没改过。** `-S` 按字面量精确匹配，大小写、空格、换行差一个字符就失配；而且它只报「出现次数发生变化」的提交。搜不到时先把字符串抄准，要模糊匹配就换 `-G` 接正则——实测 `-S "pw=123456"` 和 `-G "pw="` 都能命中同一笔提交，但后者容错得多。另外它搜的是补丁里增删的行，不是提交信息——想搜 message 里的词，用 `--grep`。

## 小结

- `--oneline` 管紧凑，`--graph` 管分支拓扑，`--grep` 管提交信息，`-S` 管代码内容的变化。
- 多个 `--grep` 是「或」，全满足要 `--all-match`；`-S` 是字面量精确匹配，正则用 `-G`。
- 终端里被分页器接住时按 `q`；脚本里用 `--no-pager`。
