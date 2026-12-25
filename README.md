# 图解教程 · 首页

<https://t.miaowuao.cn/> 的首页，列出所有教程。无构建步骤、无外部资源。除了 `index.html`，这个仓库还放着几样全站共用的东西：

- `sync.js`：跨设备同步的前端模块，各教程站都加载它；同步面板在首页。服务端和说明在 `~/tutorials-deploy`（README 的「跨设备同步」）。
- `words.html`：跨书词本和间隔复习。汇总五本英文伴读里「记下」的词条（各站的 `<前缀>-star-<页>-<词条>`），
  复习进度存在 `home-srs-<词条的键>`，一个词一条记录。原句片段和注释不另存，复习时现取章节页。
  新增英文伴读时，把它的前缀、线上目录和书名加进 `words.html` 的 `BOOKS` 和两处正则（`words.html`、`index.html` 里各一处）。

**路径上的坑**：首页线上的地址是 `/`，文件却在 `/_home/` 里，所以首页引自己目录下的文件要写 `/_home/…`，不能用相对路径。

## 新增教程

在 `index.html` 里复制一个 `<article class="tut">` 块，改链接、文字和主题色 `--tc: var(--t1..t4)`。
如果教程在 localStorage 里记录学习进度，加上 `data-progress="前缀:总数"`，首页会显示"已学完 N / 总数"。
再加上 `data-shelf="分类"`，书架视图按它分组，现有五类：计算机与工程、科学与历史、经济与商业、思想与社会、文学与传记。
写一个新名字会自动多出一类，排在最后；要调整顺序，改页尾书架脚本里的 `ORDER`。

首页默认显示成书店：上面一张「新书台」，摆最新上架的两本和你读到一半的一本（没有就再放一本新书），每本配一张手写推荐卡；
下面是分格书柜，每个 `data-shelf` 一格，封面朝外、左右翻。这些都由 `.tut` 卡片现场生成，书单仍然只有卡片这一份。
- 封面：`covers/<目录名>.jpg`，宽 300px 左右（从 Calibre 的 cover.jpg 缩出来）。没有封面图的书在卡片上写 `data-cover="none"`，页面自动画一张布面封面。有封面的写 `data-cover="宽x高"`，封面没到时先占住位置，不然手机上新书台会把页面顶下去；放好封面后跑 `python3 -I ~/my_book_companion/_tools/cover_size.py` 自动填。
- 推荐卡上的话：卡片上的 `data-pitch`，一句话；不写就取简介的第一句。
- 右上角可以切回老的卡片界面，这个选择存在本机的 `tut-view` 里（不带同步前缀，不会上传）。

## 部署

推送到 `main` 后，GitHub Actions 用 rsync 同步到服务器的 `/var/www/tutorials/_home/`，
Nginx 把 `/` 指向 `_home/index.html`。各教程在 `/var/www/tutorials/<教程名>/`，由各自的仓库部署。
需要仓库 Secret `DEPLOY_SSH_KEY`（服务器上 `deploy` 用户的一把私钥，与其他仓库分开）。
