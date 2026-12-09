# manufacturing-tech-article

制造业 B 端技术文章的撰写与审核技能。适用于 WorkBuddy、Claude Code 等支持 `SKILL.md` 的 Agent。

面向机加工、量具量仪、装备制造、工业自动化、零部件等细分行业。读者是采购、工艺、质检、设备工程师和老板——他们不为情绪买单，只为"这件事跟我像不像、有没有证据、能不能照着做"买单。

---

## 它是什么

一套判断标准，不是一套文案模板。

包含五类文体的结构骨架（选型指南、项目交付纪实、客户案例、技术科普、企业新闻）、12 项动笔前素材采集表、数据翻译四式、13 类技术稿高频病句库、最小干预修改原则、合规用语与参数规范、交付前六组自检，以及两篇带逐段批注的示范稿。

两种能力，强弱不同，先说清楚：

- **审核：能稳定用。** 规则密度够，能定位问题，且不会把作者的稿子改成模型腔。
- **写作：能保证不缺件。** 结构不会漏、素材缺口会诊断、数字会折算；但真实行业素材仍需你自己提供，它不会替你编。

---

## 怎么用

### 安装

方式一，直接复制（适合只想用）：

```bash
git clone https://github.com/tealun/manufacturing-tech-article.git
mkdir -p ~/.workbuddy/skills/manufacturing-tech-article
cp -r manufacturing-tech-article/SKILL.md manufacturing-tech-article/references manufacturing-tech-article/samples \
      ~/.workbuddy/skills/manufacturing-tech-article/
```

方式二，目录联接（适合要持续更新，推荐）：

```bash
# Windows（不需要管理员）
mklink /J "%USERPROFILE%\.workbuddy\skills\manufacturing-tech-article" "G:\Github\manufacturing-tech-article"

# macOS / Linux
ln -s ~/Github/manufacturing-tech-article ~/.workbuddy/skills/manufacturing-tech-article
```

用 Claude Code 的，把 `~/.workbuddy/skills/` 换成 `~/.claude/skills/`。

### 调用

不用记命令，说人话就行，三种模式自动路由：

| 你想做什么 | 直接说 |
|---|---|
| 审稿、打分、要修改清单 | "帮我审这篇稿子，出逐条修改清单" |
| 从零写一篇 | "按客户案例写一篇，客户是做汽车支架的" |
| 保留原意改写 | "这篇太像软文，帮我改，别动我的句式" |

写作模式会先问你要素材——客户行业、工序、改造前后耗时、一句客户原话、披露边界等 12 项。**填不满的项会列成缺口清单交给你，不靠形容词填坑。**

---

## 能带来什么

**一、改得少，但改对。**
修改走三级阶梯：换词 → 补成分 → 整句重写。整句重写只给四种情形。能用一个词解决的，不动第二个字。作者拿到改稿还认得出自己的稿子。

**二、不给"待核"。**
修改句里每个信息点都要能在原文找到出处。需要凭空补一个事实才能通顺的改法，会被换掉，而不是留个占位符让你自己填。

**三、缺素材会说出来。**
素材不够时不硬写。要么降级文体（案例改科普）、要么缩到单点、要么建议延后。判断口径是一句话：删掉所有形容词后剩不到三个事实，就是素材不够。

**四、数字可复算。**
不写"效率提升 87%"，写"按日检 120 件算，一天省下的时间差不多是一个检验员的一班"。给算式，不给结论——结论会被怀疑，算式不会。

**五、术语不删，落点要补。**
示值误差、重复性、分辨力、远心镜头这类词保留，删了显外行；要补的是术语后面那句"所以你能怎样"。内部实现细节（算法收敛、协议栈接管、通道映射）换成交付给客户的动作。

---

## 不适用

C 端消费品种草、纯品牌形象片脚本、短视频口播稿。这几类另有专门的技能。

---

## 目录

```
SKILL.md                            三模式、七维度评分、逐条清单硬约束
references/
  article-structures.md             五类文体骨架与审核重点
  writing-playbook.md               12 项素材采集表、数据翻译四式、缺口诊断
  writing-defects.md                13 类病句库，含识别方法
  revision-principles.md            最小干预阶梯、AI 腔清单、反例对照
  sentence-patterns.md              开头五式、过渡三式、收尾三式
  compliance-and-terms.md           绝对化用语、越权承诺、参数规范
  review-checklist.md               交付前六组自检
samples/
  sample-01-customer-case.md        客户案例示范稿，逐段批注
  sample-02-tech-explainer.md       技术科普示范稿，示范无客户数据时怎么写
ROADMAP.md                          维护路线、变更记录、仓库与安装位置说明
```

`README.md`、`ROADMAP.md` 与 git 元数据（`.git`、`.gitignore`、`.gitattributes`）属于仓库维护文件，不是技能内容。单独分发技能时只复制 `SKILL.md`、`references/`、`samples/`。

---

## 更新

`ROADMAP.md` 第八节是变更记录。每次实质更新追加一行。要用最新版，先看最后一行。
