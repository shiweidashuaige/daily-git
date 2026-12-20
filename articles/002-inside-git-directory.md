# `.git` 目录里到底有什么：objects、refs、HEAD 逐个看

> 上一期讲了[三大区域与文件状态](001-git-three-areas.md)，这一期拆开 `.git` 目录看内部构造。读完你会明白：所谓「版本库」，就是一堆对象文件加几个指针文本，`git log`、分支、提交哈希全都能在文件层面找到对应物。

## 先说结论

`.git` 目录里真正干活的只有三样东西：

1. **objects/**：所有内容——文件快照、目录结构、提交记录——都以对象形式存在这里，它是仓库的全部数据
2. **refs/**：所有分支和标签，每个文件就是一行「名字 → 提交哈希」的映射
3. **HEAD**：一个文本文件，记录当前分支，如 `ref: refs/heads/main`

Git 的所有高级功能，最终都落在「读对象、改引用」两件事上。

## 原理

新建仓库后，`.git` 里与本文相关的部分长这样（有节选）：

```text
.git/
├── HEAD                 内容：ref: refs/heads/main
├── refs/
│   ├── heads/           本地分支（main 文件首次提交后才出现）
│   └── tags/            标签
├── objects/
│   ├── 12/3456...       松散对象：哈希前 2 位做目录名
│   └── pack/            打包压缩后的对象包
└── index                暂存区的实体（二进制索引文件）
```

三个关键事实：

- **分支只是一个文本文件**。`refs/heads/main` 里只存一行 40 位 SHA-1 哈希，所以创建分支零成本——只是新增一个指针文件，不复制任何代码
- **一个提交对象记录三样东西**：tree 哈希（指向目录快照）、父提交哈希、作者与提交信息。提交链就是靠「父哈希」串起来的
- **对象先松散存放**，数量多了 `git gc` 会把它们打包进 pack 文件以省空间

## 动手试一试

新建空仓库，亲眼看每个文件出现的时机：

```bash
git init -b main demo              # -b 直接指定分支名，免得默认叫 master
cd demo
cat .git/HEAD                      # ref: refs/heads/main
ls .git/refs/heads                 # 空的：main 要等首次提交才落地
echo hi > a.txt && git add a.txt   # objects 下出现第 1 个对象（blob）
find .git/objects -type f          # 类似 .git/objects/25/7cc5...
git commit -m "first"              # 又多 2 个对象：tree 和 commit
cat .git/refs/heads/main           # 40 位哈希，就是这枚提交
git log --oneline                  # 短哈希与上一步一致
```

再解剖这枚提交：

```bash
git cat-file -p HEAD               # 打印提交对象：tree 哈希、作者、信息
git ls-tree HEAD                   # 这棵 tree 里有哪些 blob
```

## 三个常见的坑

**坑一：手改 refs 下的文件想「搬动分支」。**
现象：粘贴哈希时少了一位或混入空格，`git log` 报错、分支失效。
正确做法：移动分支用 `git branch -f <名字> <提交>` 或 `git reset`，Git 会保证写入格式正确。refs 文件只用来看，不用来改。

**坑二：把 `.git/index` 当垃圾文件删了。**
index 就是暂存区的实体，删掉后所有已 `add` 但未提交的内容全部丢失（工作区文件不受影响）。它有自己的二进制格式，既不能删也不能用编辑器改。

**坑三：嫌 `objects` 下松散对象太多，手动删文件给仓库「瘦身」。**
现象：仓库直接损坏，`git fsck` 报 missing blob。
正确做法：清理交给 `git gc`，它只回收不被任何提交引用的对象，被引用的一个都不会动。

## 小结

- `.git` 核心三件套：objects（全部内容）、refs（分支标签即指针文件）、HEAD（当前分支引用）
- 分支 = 存了一行 40 位哈希的文本文件，创建零成本
- 想研究内部用 `cat-file`、`ls-tree`，想清理用 `git gc`，永远别手改 `.git` 里的文件

下一篇：blob、tree、commit 三种对象是什么关系——把一次提交彻底解剖给你看。
