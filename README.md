# Byron Bai

I work on the historical syntax, morphology and word-formation of Chinese, and on turning pre-modern texts into structured, dependable corpora.

PhD student in Chinese Linguistics, Zhejiang University

My work has two sides: how the Chinese language took shape historically, and how classical texts should be read in the light of that history. The first is a question about language, the second a question about reading. Neither can be settled within a single period or a single body of material, so the evidence has to come from across the record — pre-Qin and Han manuscripts, medieval Buddhist translations, Dunhuang documents, among others. A good part of the work ends in annotation and corpus building, which is where the tools on this page come from.

我关心两件事：汉语是怎样历史地形成的，古书该怎样放在汉语史的眼光下读。前者关乎语言自身的变化，后者关乎文献的解读。两者都不能靠一个断代、一批材料来回答，因此取用的语料必须是跨时代的——先秦两汉的出土文献、中古译经、敦煌文献等等，都在范围之内。研究做到后来，相当一部分精力落在标注与语料库上；这一页上的工具，多半由此而来。

## Tools

### Chengjun · 成均古文献标注平台

Chengjun is a local application for now: it runs on one machine, with no server and no account. It handles the reading and annotation of excavated texts and classical works. What sets it apart from an ordinary document editor is the layout — text, notes and entity reference sit in parallel columns and stay in view together.

The project came out of a seminar report. Excavated texts usually reach us as 集释, a variorum in which commentary from different periods and different scholars accumulates around a short passage, so that a few lines of text may carry dozens of notes. Laid out the usual way — text above, notes below or at the foot of the page — reading means travelling back and forth, and the note loses its text. This is an old problem in reading such material, and it calls for digital infrastructure built to solve it; the platform is one attempt.

The next step is to put it online, so that several readers can annotate the same document at once.

成均古文献标注平台目前是本地应用：单机运行，不依赖服务器与账号。它处理的是出土文献与古籍的阅读和标注，与一般文档工具的区别在版面——正文、注释、实体释义分栏并置，同屏可见。

这个项目起于一次组会汇报。出土文献多以集释的形式流传，历代各家之说层层累积，一小段正文往往带着几十条注。若照常规排法，正文在上、注释在下或作脚注，读的时候就得来回翻检，注与文对不上号。这是读古文献的老问题，需要一种专门解决它的数字基础设施；这个平台就是一次尝试。

下一步是把平台搬到线上，让多人可以同时标注同一份文献。

[下载 · macOS / Windows · v1.0.1](https://github.com/Tokenswim/chengjun-platform/releases/tag/v1.0.1) ｜ [使用说明](https://github.com/Tokenswim/chengjun-platform)

### Yanzhen Corpus · 雁阵语料库

Yanzhen is a corpus of Chinese historical texts, built locally: transmitted works, excavated manuscripts and Buddhist translations from the pre-Qin period to the early modern, arranged in layers — base texts, parallel passages, and the variorum layer for excavated texts — with every retrieval returning a source coordinate and every text carrying a trust grade. The name comes from 验证, "to verify": 验证语料库 sounds like 雁阵, geese in formation, documents and small corpora lined up like birds.

It is also a way of working. The scholar asks the question and judges the result; the agent designs the retrieval, runs it and returns the evidence; the scholar judges again. The scholar stays in the loop.

What this changes is not the amount of material but the range of what can be checked — a wider view, a finer survey, and a theoretical claim that meets the evidence early, whether it is supported or found wanting.

The corpus runs on a local machine for now; a server version makes sense once it is complete enough to share.

雁阵语料库是一座本地建设的汉语史语料库，收上古至近代的传世文献、出土文献与译经，按基础层、平行层、集释层分层入库；检索返回出处坐标，每条语料都带信任等级。名字取自"验证"——验证语料库读起来像雁阵：一部部文献、一个个小语料库依次排列，如雁之成阵。

它同时也是一种用法。人提出问题，并对结果作出判断；agent 设计检索方案、执行、把证据交回，再由人判断一次。研究者始终在回路之中。

这样做的意义不在材料的多少，而在可核查的范围：视野可以更宽，调查可以更细；一个理论判断能较早拿到材料上的支持，也能较早发现材料并不支持它。

语料库目前跑在本地；等建得足够完整、可以共享，再考虑迁到云服务器上。

### Skills

Two agent skills, published with local paths and personal material removed; each states what it is for and how it proceeds.

- **文鳞册 · [wenlin-bibliography](https://github.com/Tokenswim/wenlin-bibliography)** — a filing procedure rather than a program. A newly downloaded PDF is renamed to a bibliographic convention, given a layered bookmark outline, entered in a ledger and filed where it belongs; from then on it opens with a legible table of contents and can be cited without searching. I do not use a reference manager — the reading and the notes happen locally — so the procedure answers one question: what has to happen before a downloaded file counts as part of the library.

- **同经异译与梵汉对勘 · [buddhist-parallel-corpus](https://github.com/Tokenswim/buddhist-parallel-corpus)** — given a passage from a Chinese Buddhist translation, locate the other translations of the same scripture and align the Sanskrit where it survives.

两个 agent skill，发布时去掉本地路径与个人信息，只说明用途与步骤。

- **文鳞册** —— 一套文献入库的做法，不是软件。新下载的 PDF 按文献格式改名、插入分层书签、登记入台账、归到相应位置；此后每次打开，目录清楚，引用可直接取用。我没有用文献管理软件，习惯在本地读、在本地做笔记，所以这套程序只解决一件事：一份文件下载之后，怎样才算真正入了库。

- **同经异译与梵汉对勘** —— 给定一段汉译佛典，找出同一部经的其他译本，并在梵本存世处作梵汉对齐。
