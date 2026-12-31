# git alias：把长命令变成肌肉记忆（含 10 个实用别名）

> 每天一篇 Git 实操短文，命令全部实测、直接可用。今天是一年里的最后一天，给你推荐一批最值得留下的 Git 别名——新年的第一件事，让手速再快一点。

## 先说结论

- git alias（别名）就是配置文件里的一行映射：把一段你懒得敲的命令绑定到一个短名字上，存储在 git config 里，**不改变任何 Git 行为**，只是替你转译。
- 定义方式两种：普通别名 `git config --global alias.cm "commit -m"`；以 `!` 开头的 **shell 别名**可以执行任意 shell 命令，甚至内嵌其他命令展开。
- 它只存在于**配置它的那台机器/那个配置文件**里。换台电脑、换个 CI 环境，别名就没了——别把 `git st` 写进必须依赖的脚本。

## 原理：别名只是 config 的转译

在真实仓库里定义一个别名，再看它落到哪里（下文所有输出均为 Git 2.56.1 实测）：

```bash
$ git config --global alias.cm "commit -m"
$ cat ~/.gitconfig
[alias]
	cm = commit -m
```

就是 `[alias]` 段里的一行。之后执行 `git cm "msg"` 时，Git 发现 `cm` 不是内置命令，查 alias 表，把剩下的参数原样拼到 `commit -m` 后面去执行——所以 `git cm "second via alias"` 完全等价于 `git commit -m "second via alias"`，实测输出：

```
[main 075d308] second via alias
 1 file changed, 1 insertion(+)
```

普通别名只能拼接在命令后面，**不能插中间**（`alias.cm "commit"` 后面接 `-m msg` 可以，但没法让参数出现在 `-m` 之前）。需要任意拼接时，用 shell 别名：以 `!` 开头，Git 直接把它交给 shell 执行：

```bash
$ git config --global alias.hello "!echo hello from shell"
$ git hello
hello from shell
```

`!` 别名还有一个重要特性：**永远从仓库根目录运行**。在 `sub/` 子目录里执行 `!pwd`，输出的是仓库根 `/d/…/alias-demo` 而不是当前子目录——它后面藏着的所有相对路径都按仓库根解析（这是坑三）。

列出当前所有别名的一把好手：

```bash
$ git config --get-regexp '^alias'
alias.cm commit -m
alias.aa add --all
alias.unstage restore --staged
...
```

## 动手试一试：10 个实用别名

逐条定义（都写进 `--global`，所有仓库可用）：

```bash
git config --global alias.st "status -sb"
git config --global alias.sw "switch"
git config --global alias.br "branch"
git config --global alias.cm "commit -m"
git config --global alias.aa "add --all"
git config --global alias.unstage "restore --staged"
git config --global alias.last "log -1 HEAD --stat"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.pushup '!git push -u origin $(git branch --show-current)'
```

实测效果逐一过（可在测试仓库复现）：

- `git st`：单行状态 + 分支跟踪信息，输出 `## main` 一行起步；
- `git sw -c dev`：`Switched to a new branch 'dev'`，和 `git switch` 一致；
- `git br`：分支列表，`* main` 当前分支带星号；
- `git cm "msg"`：等价 `commit -m`；
- `git aa`：`add --all`，新文件、修改、删除一把抓——实测删除 `app.txt`、新增 `lib.txt` 后状态区直接显示 `D  app.txt` / `A  lib.txt`；
- `git unstage w.txt`：把误 `add` 的文件退回工作区，状态从 `A  w.txt` 变 `?? w.txt`（`--staged` 是 `reset HEAD --` 的现代替代，见第 014 期前先记住它能用）；
- `git last`：只看最后一条提交的改动统计，`log -1 HEAD --stat` 的缩写；
- `git lg`：一图流历史，`--oneline --graph --decorate --all` 四件套；
- `git undo`：软回退上一条提交，改动完整退回暂存区——实测 `git undo` 后 `git log` 只剩 `base`，而暂存区里 `D  app.txt` / `A  lib.txt` 原封不动，改完信息再 `cm` 一次就好；
- `git pushup`：把当前分支推上去并自动建立跟踪，不用手敲 `git push -u origin 当前分支名`。

最后这个 `pushup` 值得单独看一眼，它演示了 shell 别名的进阶玩法：

```bash
$ git config --get alias.pushup
!git push -u origin $(git branch --show-current)
$ git sw -c b3        # 新建分支并提交后
$ git pushup
 * [new branch]      b3 -> b3
branch 'b3' set up to track 'origin/b3'.
```

`$(git branch --show-current)` 在**每次运行时**才展开成当前分支名——前提是定义时用单引号（原因见坑二）。

## 三个常见的坑

**坑一：换台机器，别名全没了。** 别名只活在配置它的机器上。换个干净环境（CI、新同事的电脑、刚装好的服务器），`git st` 直接翻车，实测：

```
$ git st
git: 'st' is not a git command. See 'git --help'.

The most similar commands are
	status
	reset
	stage
	stash
```

Git 还好心猜了四个相似命令，但没有一个能替你执行。所以：演示和给别人看的文档里永远写全称 `git status`；别名是**你自己的手速层**，不是公共接口。落地方式是把那 10 行 `git config` 写成一份初始化脚本，新机器一键重建。

**坑二：定义 shell 别名时引号用错，`$(...)` 提前展开。** 对比两种定义：

```bash
# 单引号：$(...) 原样存进 config，每次运行时展开（正确）
$ git config --global alias.pushup '!git push -u origin $(git branch --show-current)'
# 双引号：你的 shell 立刻展开 $(...)，存进去的是定义那一刻的分支名
$ git config --global alias.pushup "!git push -u origin $(git branch --show-current)"
$ git config --get alias.pushup
!git push -u origin main          # 永远只会推 main，换个分支就推错
```

规则很简单：shell 别名定义里带 `$(...)`、`$@` 这类需要**运行时**求值的东西，一律用单引号。存完用 `git config --get alias.名字` 检查一眼，看到 `$(` 还活着才算对。

**坑三：`!` 别名永远从仓库根运行，不认你当前所在目录。** 在子目录里定义“看当前目录文件”的别名会失灵：实测在 `sub/` 下执行 `!pwd`，返回的是仓库根路径；一个 `!cat sub/f.txt` 从仓库根和 `sub/` 里跑都能输出内容——因为它找的始终是「仓库根/sub/f.txt」。想把 `!` 别名写成对“当前目录”敏感的命令，得在命令里自己带上 `$(git rev-parse --show-prefix)` 之类的相对路径补偿；多数时候更省事的做法是：普通别名够用就别上 `!`。

## 小结

- alias 是 config 转译：`alias.st "status -sb"` 存进 `.gitconfig`，`git st` 执行时拼参转发，零魔法。
- `!` 开头是 shell 别名，能执行任意命令并做运行时展开；它固定从仓库根运行，相对路径按根解析。
- 别名是私人手速工具：换机器即失效（`git: 'st' is not a git command`），公共文档写全称，初始化脚本一键重建。
- 十个别名抄走即用：`st / sw / br / cm / aa / unstage / last / lg / undo / pushup`。

新年快乐，明年见。
