# Byron Bai

I work on the historical syntax, morphology and word-formation of Chinese, and on turning pre-modern texts into structured, dependable corpora — fuel for research on the history of the language.

PhD student in Chinese Linguistics, Zhejiang University

I work on two questions that meet in the middle. One is where the Chinese language came from; the other is how classical texts should be read in the light of its history. Neither can be answered from a single period or a single corpus, so the work runs across the documentary record — pre-Qin and Han excavated manuscripts, medieval Chinese Buddhist translations, Dunhuang documents, etc. Much of it ends in annotation schemes and corpora, which is where the tools on this page come from.

我的问题有两个，一个偏古，一个偏今：汉语从哪里来；古文献该怎样放在汉语史的眼光下读。两头都不能靠一个时代、一批材料回答，所以我做的是通史——材料跟着问题走，先秦两汉出土文献、中古译经、敦煌文献等等都用得上。这些工作最后大多落成标注方案和语料库，这页上的工具就是这么来的。

## Tools

### Chengjun · 成均古文献标注平台

Chengjun is, for now, a local application: it runs on a single machine, with no server and no account. It serves the reading and annotation of excavated texts and classical works, and what separates it from an ordinary document tool is a matter of layout — text, notes and entity reference occupy parallel columns that remain in view at the same time.

It began with a seminar report. Excavated texts commonly survive as 集释, a variorum in which the accumulated commentary of successive periods and different hands gathers around a short passage, which may carry dozens of notes for a few lines of text. Set in the usual way — text above, notes below or at the foot of the page — such a document becomes unreadable: every note sends the eye away and the reader loses the line under annotation. Reading this material has always meant living with that difficulty. What was missing was an infrastructure built for it.

The next step is to move the platform online, so that several readers can annotate one document at once. The present version remains deliberately local and self-contained.

成均古文献标注平台目前是一个本地应用：单机运行，不需要服务器，也不需要账号。它服务于出土文献与古籍的阅读和标注；与一般文档工具的区别在版面本身——正文、注释与实体释义分栏并置，同屏可见。

它的起点是一次组会汇报。出土文献的通行形态是集释：历代、各家之说层层累积，一段短小的正文往往承载数十条注释。这类材料若按常规排法处理——正文在上，注释在下或作脚注——阅读时便要反复上下翻检，注与文之间的对应关系难以维持。这是读古文献材料长期存在的困难，所缺的是一种为它而设的基础设施。

下一步是把平台迁到线上，使多人能够同时对同一份文献作标注；目前的版本仍刻意保持本地与自足。

### Yanzhen Corpus · 雁阵语料库

Yanzhen Corpus is not a collection of texts but a procedure for building one.

The name is a pun: 验证语料库, "the corpus that verifies", sounds like 雁阵 — geese in formation. Documents and small corpora line up like birds in flight.

What matters is the division of labour inside a human–machine loop. The scholar poses the question and judges what comes back; the agent designs a retrieval plan — usually a compound one, several conditions at once — executes it, and returns the evidence to the scholar. The scholar decides again. It is a human-in-the-loop procedure, and it can be run repeatedly.

What this changes is not the volume of material but the range of what can be checked. The view can be wider, the survey finer-grained, and a theoretical claim can be brought to the evidence early — either to be supported by it, or to be found unsupported before more is built on it.

The arrangement rests on a single conviction: judgement, and taste, stay on the human side. The corpus runs on a local machine for now; a server version becomes worth building once the collection is complete enough to share.

雁阵语料库不是一批语料，而是一套造语料的程序。

名字是谐音：验证语料库——"用来验证的语料库"，读起来像雁阵。一部部文献、一个个小型语料库依次排列，如雁之成阵。

要紧的是人机协同中的分工。研究者提出问题，并对返回的结果作出判断；agent 设计检索方案（往往是复合的，多个条件同时成立），把它跑出来，再把证据交回研究者手上；研究者再作一次判断。这是一个把人放在回路中的流程，可以反复运行。

它改变的不是材料的数量，而是可核查的范围：视野可以更宽，调查可以更细；理论上的判断能较早拿到材料上的支持，也能较早发现材料并不支持它，而不至于在可疑的前提上继续搭建。

这套安排基于一个想法——判断与品味留在人这一边。语料库目前跑在本地；等语料建得足够完整、可以共享，再考虑迁到云服务器上。

### Skills

Two agent skills, published with local paths and personal material removed; each states what it is for and how it proceeds.

- **文鳞册 · bibliography** — less a program than a procedure for taking a file in. A new PDF is renamed to a bibliographic convention, given a layered bookmark outline, entered in a ledger and filed; afterwards it opens with a legible table of contents and can be cited without further searching. I manage my library this way rather than through a reference manager, because the reading and the notes happen locally, on the machine.

- **同经异译与梵汉对勘 · parallel texts** — given a passage from a Chinese Buddhist translation, locate the other translations of the same scripture and align the Sanskrit where it survives.

两个 agent skill，发布时去掉本地路径与个人信息，只说明用途与步骤。

- **文鳞册 · 文献管理** —— 与其说是软件，不如说是一套入库程序：一份新的 PDF 到手，按文献格式改名、插入分层书签、登记入台账、归入相应位置。此后每次打开，目录清楚，引用可直接取用，不必再翻查。这是我自己管理文献的办法——没有用文献管理软件，习惯在本地读、在本地做笔记——所以它只解决一件事：一份文件下载之后，怎样才算真正入了库。

- **同经异译与梵汉对勘** —— 给定一段汉译佛典，找出同一部经的其他译本，并在梵本存世处作梵汉对齐。
