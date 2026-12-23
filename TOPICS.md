# 选题清单（Topic Pool）

规则：每期从下方选取**一个**未勾选的主题写成一篇文章，写完把对应行从 `[ ]` 改成 `[x]`。
若某个主题与既有文章重复、或时效性差、或能找到明显更好的选题，可以跳过它，并把自拟的新主题以新条目追加到对应分类下（同样遵守编号与勾选规则）。禁止重复发布同一主题。

## 基础与心智模型

- [x] Git 三大区域与文件状态：搞懂 add、commit 到底发生了什么
- [x] `.git` 目录里到底有什么（objects / refs / HEAD 逐个看）
- [x] 三种对象 blob、tree、commit 是什么关系：一次提交的解剖
- [x] 内容寻址与 SHA-1：为什么 Git 几乎不会弄丢你的代码
- [ ] detached HEAD 是什么：什么时候会遇到、怎么安全离开
- [ ] 引用 refs 与 HEAD 的本质：分支只是一个 41 字节的文件
- [ ] `.gitignore` 的正确写法：目录、通配符、取反与已跟踪文件的坑
- [ ] git alias：把长命令变成肌肉记忆（含 10 个实用别名）

## 提交与历史

- [ ] 写好 Commit Message：Conventional Commits 实战规范
- [ ] git log 的实用姿势：--oneline / --graph / --grep / -S 各能解决什么问题
- [ ] git show 与 git diff：读懂每一次改动的四种 diff
- [ ] git blame 进阶：-w -M -L 让追溯代码归属更精准
- [ ] git commit --amend：修改最后一次提交的正确姿势与危险边界
- [ ] git cherry-pick：把一个提交「摘」到另一个分支，冲突了怎么办
- [ ] 交互式 rebase：squash / reword / drop 整理提交历史的实操
- [ ] git bisect：二分查找，几分钟定位引入 bug 的提交

## 分支与合并

- [ ] 分支的本质：创建分支为什么是零成本的
- [ ] git merge 的三种结果：fast-forward、三方合并与冲突
- [ ] --no-ff 与 --squash 合并策略怎么选：一条 PR 的完整对比
- [ ] 解决冲突的标准流程：<<<<<<< 到 git add 的每一步该做什么
- [ ] git stash 正确用法：暂存现场、查看、恢复与 pop 冲突处理
- [ ] git switch 与 git restore：新命令终于把 checkout 讲清楚了
- [ ] origin/main 到底是什么：远程追踪分支与 upstream 设置
- [ ] git branch 管理技巧：-d -D -m -vv 与批量清理已合并分支

## 变基与历史改写

- [ ] rebase 的本质：把一串提交「复制」到新基底，会发生什么
- [ ] rebase vs merge：黄金法则——公共分支永远不要 rebase
- [ ] git pull --rebase：为什么它能让你少几十个无意义 merge commit
- [ ] --force-with-lease：比 -f 更安全的强制推送
- [ ] 改写已推送历史的边界：什么时候绝对不能 rebase -i
- [ ] git reflog：后悔药——找回 reset 掉、删掉的提交

## 撤销与恢复

- [ ] 撤销未提交的修改：git restore 的三种常见场景
- [ ] git reset 三种模式：--soft / --mixed / --hard 到底差在哪
- [ ] 撤销已推送的提交：git revert 及其在合并提交上的特例 -m
- [ ] 从任意历史提交恢复单个文件的三种方法
- [ ] 误删分支 / 误 hard reset：reflog + branch 挽救实战
- [ ] git clean：清理未跟踪文件，为什么永远先加 -n

## 远程协作

- [ ] git remote 全操作：添加、改名、换地址、删除与多远程
- [ ] git fetch vs git pull：为什么推荐先 fetch 再决定
- [ ] git push 的各种姿势：-u、推送 tag、删除远程分支
- [ ] PR 工作流全流程：从 fork 到被合并的完整演示
- [ ] 保护分支 + Code Review 的最小实践（小团队可直接抄）
- [ ] 多人协作冲突高发场景：同时改一行、删文件、重命名怎么处理
- [ ] SSH key vs HTTPS token：Git 认证方式怎么选、怎么配
- [ ] 常见报错急救：dubious ownership、non-fast-forward、permission denied

## 工作流与工程实践

- [ ] Git Flow vs GitHub Flow vs Trunk-Based：团队规模决定选择
- [ ] 一个仓库多项目：monorepo 下的 Git 协作要点
- [ ] git tag 与发布流：语义化版本、annotated tag、GitHub Release
- [ ] git worktree：一个仓库多个工作目录，并行开发不切分支
- [ ] submodule 的正确打开方式，以及 subtree 这个替代方案
- [ ] 大文件别硬塞：Git LFS 入门与迁移
- [ ] CI 里的 Git：浅克隆 --depth=1 与 actions fetch-depth 的取舍
- [ ] 敏感信息已经提交了怎么办：filter-repo 清历史 + 立刻换密钥

## 高级特性

- [ ] Git 钩子入门：pre-commit 与 commit-msg 自动把关
- [ ] husky + lint-staged：现代工程的钩子管理思路
- [ ] git rerere：让重复出现的冲突自动复用上次的解决方案
- [ ] .gitattributes：换行符、diff、merge 策略按路径定制
- [ ] 浅克隆与部分克隆：--depth 与 --filter 的适用场景
- [ ] git bundle：没有网络也能完整传递仓库
- [ ] git maintenance 与仓库性能：什么时候该 gc、repack
- [ ] 裸仓库与服务器部署：用 post-receive 钩子实现 push 即上线

## 实战与排错

- [ ] 一次完整的功能开发：branch → commit → PR → review → merge → 清理
- [ ] 仓库为什么这么大：诊断并清除误提交的大文件
- [ ] 换行符战争：CRLF / LF / autocrlf / safecrlf 的终局方案
- [ ] 中文文件名乱码：core.quotepath 与编码问题的排查
- [ ] git clone / push 很慢：代理、镜像与 SSH over 443 的解决思路
- [ ] Git 配置分层：system / global / local 与一份推荐配置清单
