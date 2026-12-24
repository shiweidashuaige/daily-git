# 引用 refs 与 HEAD 的本质：分支只是一个 41 字节的文件

> 分支、标签、远程分支、HEAD，在 Git 眼里是同一种东西：引用。读完这篇，创建分支、切换分支这些每天都在用的操作会瞬间变得「透明」。

## 先说结论

前几篇确认过：每次提交在 Git 里是一个 commit 对象，SHA-1 哈希就是它的地址。这篇补上最后一块拼图——**分支只是写着某个提交哈希的、可移动的书签**。`git branch dev` 不复制任何历史，只是在 `.git/refs/heads/` 下新建一个 41 字节（40 位哈希 + 1 个换行符）的文本文件；切换分支也不过是改一下 `HEAD` 文件里登记的书签名，再把工作区对齐过去。Git 快不是玄学，是数据结构本来就便宜。

## 原理

[上一篇](003-blob-tree-commit.md)解剖过 commit 对象，[SHA-1 那篇](004-content-addressing-sha1.md)讲过「哈希即地址」。引用层是架在对象库之上的目录系统，全部家当都在 `.git` 里：

```text
.git/
├── HEAD                 ← 符号引用，内容形如 "ref: refs/heads/main"
├── refs/
│   ├── heads/
│   │   ├── main         ← 41 字节：main 当前指向的提交哈希
│   │   └── dev          ← 41 字节：dev 当前指向的提交哈希
│   ├── tags/            ← 标签引用（refs/tags/<名字>）
│   └── remotes/         ← 远程分支的本地缓存（refs/remotes/...）
└── packed-refs          ← gc 之后松散引用会被打包进这里
```

从 HEAD 找到一次提交，链条只有两步：

```text
HEAD ─「ref: refs/heads/main」→ refs/heads/main ─ 40 位哈希 → commit 对象
```

这条链也解释了两类底层命令：`git rev-parse main`、`git rev-parse HEAD` 是公开版的「读文件」，把链条走到头吐出哈希；`git update-ref refs/heads/dev <目标哈希>` 是公开版的「写文件」。你在上层敲的 `git branch -f`、`git reset`、快进合并……最终都落到对引用文件的改写。

## 动手试一试

```bash
mkdir refs-demo && cd refs-demo && git init -b main -q
echo hello > a.txt && git add a.txt && git commit -q -m "first"

# 1. 分支的真实身份：一个 41 字节的文本文件
git branch dev
wc -c < .git/refs/heads/dev
# 41

# 2. 文件内容就是 dev 指向的提交哈希
cat .git/refs/heads/dev
# 与 git rev-parse dev 的输出逐字符相同
git rev-parse dev

# 3. HEAD 是符号引用：存的不是哈希，是另一个引用的名字
cat .git/HEAD
# ref: refs/heads/main
git symbolic-ref HEAD
# refs/heads/main

# 4. 让 HEAD 直接存哈希：进入 detached HEAD 状态
git checkout --detach
cat .git/HEAD
# 输出变成一个 40 位哈希，不再以 "ref: " 开头
# 此时 git symbolic-ref HEAD 会报错：
# fatal: ref HEAD is not a symbolic ref

git switch -           # 切回 main，HEAD 恢复为符号引用

# 5. 引用会被打包：gc 之后 refs/heads 目录变空
git gc -q
ls .git/refs/heads
# 通常已经空了：main 和 dev 都被打包
cat .git/packed-refs
# # pack-refs with: peeled fully-peeled sorted
# 之后每行一条：40 位提交哈希 + 引用名
```

## 三个常见的坑

**1. clone 下来，`.git/refs/heads` 里是空的**
为了让仓库更紧凑，clone 和 `git gc` 会把松散引用合并进单个 `.git/packed-refs` 文件，再删掉原 loose 文件。分支并没有丢——读取引用时两个位置都会查，loose 优先于 packed。推论：不要手工编辑这两处文件，改引用一律用 `git update-ref` 或对应的高级命令，加锁和打包都交给 Git 处理。

**2. 在 detached HEAD 里提交了，切回分支后提交「不见了」**
HEAD 直接存哈希时，新提交不属于任何分支；切走那一刻没有任何引用指向它，`git log` 自然看不到。但提交对象还躺在对象库里——[SHA-1 那篇](004-content-addressing-sha1.md)说过，只要对象在，代码就丢不了：用 `git reflog` 找到那一步的哈希，再执行 `git branch rescue <哈希>`（换成你查到的哈希）就能挂回来。当场预防只需一句 `git switch -c new-branch`，先建引用再切走。

**3. 以为 origin/main 是远程服务器上的指针**
它其实是本地文件 `refs/remotes/origin/main`，记录着你上次 `git fetch` 时远程 main 的位置快照。远程分支前进了，本地的 origin/main 纹丝不动，直到下次 fetch 才被改写。所以「fetch 之后 `git log origin/main` 才能看到新提交」——fetch 更新的就是这个缓存文件。

## 小结

- 分支、标签、远程分支都是引用文件：40 位哈希 + 换行 = 41 字节；HEAD 是指向引用名的符号引用。
- 读引用用 `git rev-parse` / `git symbolic-ref`，写引用用 `git update-ref`；引用可能打包在 `.git/packed-refs` 里，loose 优先于 packed。
- detached HEAD 下的提交不属于任何分支，切走前先 `git switch -c`；已经丢了就 `git reflog` 找哈希挂回。