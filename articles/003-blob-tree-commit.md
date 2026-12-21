# 三种对象 blob、tree、commit 是什么关系：一次提交的解剖

> 上一期拆开了 [.git 目录](002-inside-git-directory.md)，知道仓库就是「一堆对象 + 几个指针」。这一期把最核心的三种对象彻底解剖，读完你能给任意一次提交画出完整的对象图，真正看懂 Git 到底存了什么。

## 先说结论

三种对象各管一件事，缺一不可：

| 对象 | 存什么 | 不存什么 |
| --- | --- | --- |
| blob | 文件内容（一串字节） | 文件名、路径 |
| tree | 目录条目：权限 + 类型 + 哈希 + 名字 | 文件内容本身 |
| commit | 根 tree 哈希、父提交、作者与提交者、说明 | 任何文件内容 |

三者串成一条链：**commit 指向一个 tree，tree 指向若干 blob 和子 tree**。所谓一次提交，就是给整个项目某一时刻的完整快照加了一层「封皮」。

## 原理

以上期 demo 仓库为例，一次提交的对象关系长这样：

```text
commit 对象
├── tree ────────→ 根目录 tree
│                  ├── blob  hello.txt（只有内容，没有名字）
│                  └── tree  src/
│                        └── blob  app.py
└── parent ──────→ 上一次提交（首次提交没有这一行）
```

三个关键事实：

- **文件名不在 blob 里，在 tree 里**。blob 是纯粹的内容，相同内容在仓库里永远只有一个 blob；叫什么名字、放在哪个目录，由 tree 条目说了算
- **tree 只描述一层目录**，子目录是另一个 tree 对象，靠条目里的哈希串起来，和 blob 的组织方式完全同构
- **commit 只做打包**：根 tree + 父提交 + 谁在什么时候提交 + 一行说明。它不存 diff——Git 存的永远是完整快照，平时看到的「差异」都是需要时算出来的

## 动手试一试

建个小仓库，亲手把一次提交拆开看（注释即预期输出）：

```bash
git init -b main demo && cd demo
echo "hello git" > hello.txt
mkdir src && echo "print('hi')" > src/app.py
git add . && git commit -m "first"

git cat-file -p HEAD            # 提交对象本身
# tree 0be81d5b8cec43419871cb3f0b180c91f7f64f19
# author Demo <demo@example.com> 1797825954 +0800
# committer Demo <demo@example.com> 1797825954 +0800
#
# first

git ls-tree HEAD                # 根 tree：权限 类型 哈希 文件名
# 100644 blob 8d0e41234f24b6da002d962a26c2495ea16a425f  hello.txt
# 040000 tree 755d89e1c086583a7bef11c39dbdd6859858a3f6  src

git ls-tree HEAD src/           # 子目录是另一个 tree，接着往里看
# 100644 blob 9f1b437537a2acdadafd3174f6f0af9c1a04f5e4  src/app.py
```

哈希与时间戳每次运行都会不同，条目格式一致。再验证一个结论：

```bash
echo "hello git" > copy.txt     # 与 hello.txt 内容完全相同
git add copy.txt
git ls-files -s                 # 暂存区里每个文件对应的 blob 哈希
# 100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0  copy.txt
# 100644 8d0e41234f24b6da002d962a26c2495ea16a425f 0  hello.txt
# 100644 9f1b437537a2acdadafd3174f6f0af9c1a04f5e4 0  src/app.py
```

copy.txt 和 hello.txt 名字不同，blob 哈希却完全一样——仓库里只存了一份内容。这也是「只改文件名不改内容，提交体积几乎不变」的原因。

## 三个常见的坑

**坑一：以为 blob 里存着文件名，用 `cat-file` 查「这个 blob 对应哪个文件」。**
现象：`git cat-file -p <哈希>` 打出来的只有内容，翻遍了也找不到文件名。名字和路径是 tree 的职责，blob 根本不知道自己叫什么。反过来看，`git log --follow` 能追踪重命名、相同内容只存一份，全靠这种「内容与名字分离」的设计。

**坑二：空目录怎么都提交不上去。**
现象：新建了空目录，`git add .` 之后 `git status` 依然显示 nothing to commit。原因就藏在对象模型里：tree 的条目必须指向 blob 或子 tree，空目录里什么对象都没有，自然进不了快照。想占位就放一个空文件（约定俗成叫 `.gitkeep`）再 add。

**坑三：以为 commit 里存的是改动（diff），担心历史越长仓库膨胀越快。**
commit 指向的是 tree，也就是完整快照；相邻两次提交的差异是 `git diff` 现场计算的，加上相同内容共享 blob，仓库远比想象中省空间。真正让仓库膨胀的是大量二进制大文件，那属于 Git LFS 的主场，后面单独讲。

## 小结

- blob 存内容、tree 存名字，commit 把根 tree 和父提交打包成一次提交
- 相同内容的文件共享同一个 blob；文件名与路径信息都记录在 tree 条目里
- 空目录进不了版本库，用 `.gitkeep` 占位；`git diff` 显示的差异是算出来的，仓库存的永远是快照

下一篇：内容寻址与 SHA-1——为什么 Git 几乎不会弄丢你的代码。
