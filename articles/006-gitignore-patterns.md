# `.gitignore` 的正确写法：目录、通配符、取反与已跟踪文件的坑

> 「规则明明写了，为什么 `git status` 里还有它？」——九成答案只有两个：文件已经被跟踪，或者规则被别的行覆盖。这篇把 `.gitignore` 的匹配规则、取反的边界和调试方法一次讲透，并给你一条能当场定位任何忽略问题的命令。

## 先说结论

`.gitignore` 只做一件事：Git 扫描工作区时，告诉它**哪些未跟踪的文件不用看**。由此推出两条铁律：它对已跟踪文件完全无效；同一个文件里，后面的规则覆盖前面的。排查忽略问题时别猜，直接跑 `git check-ignore -v <路径>`，它会告诉你命中的是哪个文件的第几行、哪条规则。

## 原理

Git 在 `git status`、`git add` 等操作扫描工作区时逐路径匹配忽略规则，被命中的未跟踪文件直接从候选名单里消失（「未跟踪」是什么，见[第一篇](001-git-three-areas.md)）。规则语法核心是四行：

```text
*.log         # 无斜杠：匹配任意层级的 .log 文件
build/        # 尾斜杠：任意层级名为 build 的目录
/readme       # 前导斜杠：锚定在本 .gitignore 所在目录
doc/**/*.pdf  # ** 才跨目录层级，单个 * 不跨 /
```

优先级从高到低：命令行传入的规则 > 更深目录里的 `.gitignore` > 更浅目录的 `.gitignore` > `.git/info/exclude`（只对本仓库生效，不进版本库）> `core.excludesFile` 指定的全局忽略文件。同一来源内，后面的行覆盖前面的行。

## 动手试一试

以下命令在 Git Bash 中整段粘贴即可（输出均在 Git 2.56.1 下实测）：

```bash
mkdir ignore-demo && cd ignore-demo && git init -b main -q

# 先跟踪一个 .log 文件（此时还没有任何规则）
echo hello > keep.log
git add keep.log && git commit -q -m "add keep.log"

# 写规则
cat > .gitignore <<'EOF'
*.log
build/
!important.log
EOF
git add .gitignore && git commit -q -m "add gitignore"

# 未跟踪文件按规则过滤：a.log 被忽略，important.log 被 ! 取回
touch a.log important.log build.txt
mkdir build && touch build/out.txt
git status --short
# ?? build.txt
# ?? important.log

# 调试：显示命中的 文件:行号:规则（两列以制表符分隔）
git check-ignore -v a.log
# .gitignore:1:*.log	a.log

# 没有任何规则命中时：无输出，退出码 1
git check-ignore -v build.txt

# 已跟踪的 keep.log 不受规则影响
echo world >> keep.log
git status --short
#  M keep.log

# 让规则真正生效：移出索引（工作区文件保留），提交后 keep.log 彻底消失
git rm --cached keep.log && git commit -q -m "untrack keep.log"
git status --short
# ?? build.txt
# ?? important.log
```

## 三个常见的坑

**坑 1：规则写了，文件照旧被跟踪。** `.gitignore` 只拦未跟踪文件，文件一旦 `git add` 过，规则对它形同虚设。解法是 `git rm --cached <文件>`（保留工作区文件）并提交。高频事故场景：`.env` 已经提交甚至推送，才想起来补规则——先 `rm --cached`；密钥已经出过门的话，还得立刻换密钥、清理历史，补一条规则只是防止下一次再犯。

**坑 2：`!` 取反救不回「被排除目录」里的文件。** 目录被整体排除后，Git 根本不会进入它扫描，里面的取反规则全部失效：

```text
cache/            # 目录被整体排除
!cache/keep.txt   # 永远不生效：keep.txt 照样隐藏
```

实测中 `git check-ignore -v cache/keep.txt` 指向的是 `cache/` 那一行，而不是取反行。正确写法是排除「目录下的内容」，让目录本身保持可见：

```text
cache/*           # 排除 cache 下所有内容，但目录本身「半开」
!cache/keep.txt   # 生效，keep.txt 重新出现在 git status
```

推论：只要父目录被排除，无论取反写得多么精确都救不回来，只能调整排除规则让父目录「半开」。

**坑 3：不知道哪条规则在起作用。** 仓库里可能同时存在根目录和各子目录的多个 `.gitignore`，外加 `.git/info/exclude` 和全局忽略文件，深层的覆盖浅层的。别靠猜：

```bash
git check-ignore -v 路径        # 命中则显示 文件:行号:规则 及其来源
git status --ignored --short   # !! 开头的行就是被忽略的文件
```

子目录规则还能反过来覆盖根目录：实测在 `sub/.gitignore` 里写一行 `!keep.log`，根目录的 `*.log` 就管不着 `sub/keep.log` 了，`check-ignore` 显示命中来源是 `sub/.gitignore:1`。

## 小结

- `.gitignore` 只影响未跟踪文件；已跟踪的先 `git rm --cached` 移出索引，规则才生效。
- 无斜杠匹配任意层级，尾斜杠只匹配目录，`**` 才跨目录；同一文件里后面的行覆盖前面的行。
- 调试记住一条命令：`git check-ignore -v <路径>`，命中来源、行号、规则一目了然。
