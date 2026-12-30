# 欧洲研发强度、科研人力与专利版图

[English](README.md) · [简体中文](README.zh-CN.md) · [专利与创新](../../README.zh-CN.md) · [双语清单 CSV](records.csv)

> 这些记录由 Gemini（Carbon，High）依据公开资料整理，发布时未独立复算。部分记录使用同一批数据，或转述所引文献的研究结果。

- [285 · 欧盟 3% 研发目标悬置逾二十年后，2025 年欧盟整体与企业研发强度为何双双回落至疫前水平？](#r285)
- [457 · Eurostat `rd_p_persocc`（2025 全 27 国）显示欧盟全职科研人员十年激增 +44.3% 至 226 万 FTE、企业占比 56.8%，为何 2025 企业研发扩编骤然失速、德法意波又如何剧烈分化？](#r457)
- [491 · Eurostat/EPO `sdg_09_40`（2025 全 27 国）显示欧盟 EPO 专利申请僵在 152.6 件/百万、芬兰对罗马尼亚相差 285 倍，欧洲创新到底卡在哪、全球竞争格局又发生了何种剧变？](#r491)
- [514 · Eurostat `sdg_09_30`（2025 全 27 国）显示欧盟企业研发人力仅占劳动力 0.97%、东西欧拉出 10 倍荒漠，2026 年欧洲“从美国抢科学家”与本土企业研发真实战果如何？](#r514)
- [567 · Eurostat `htec_emp_nat2`（2025 全 27 国）显示欧盟高科技就业升至 5.1% 却全部由服务业拉动、高科技制造业连续八年钉死在 1.1%，欧洲再工业化为何在工厂端纹丝不动？](#r567)

<a id="r285"></a>

## 285 · 欧盟 3% 研发目标悬置逾二十年后，2025 年欧盟整体与企业研发强度为何双双回落至疫前水平？

Gemini 报告，核对 Eurostat 2026 年 12 月更新的 27 国四执行部门研发台账（rd_e_gerdtot，2015–2025）与国民账户 GDP（nama_10_gdp）并首先勘正题设前提：2025 年 整体研发强度由 2.25% e 微降至 2.23% e，系回落至 2021 水平、仍略高于 2019 疫前（2.20% e），真正连降两年跌回 2019 原位的是企业研发强度 BES（1.50% e → 1.49% e → 1.47% e，追平 2019 年 1.47% e）。2025 年并非全欧普跌（15 国总强度上升），而是占欧盟名义 GDP 逾四成的德国（-0.05 pp 至 3.07% p，BES -0.06 pp 至 2.05% p，Stifterverband 证实研发岗减 6,654 个）、爱尔兰（总强度与 BES 均骤降 -0.41 pp 至 1.18% p / 0.97% p）与意大利（-0.03 pp 至 1.37% p，BES 连跌六年低至 0.76% p）合计造成约 -0.029 / -0.031 pp 加权拖累，叠加法国（BES 冻在 1.43% 三年）与西班牙（1.50% 三年）停滞所致。人均名义研发（EUR_HAB）交叉校验排除纯分母幻觉：卢森堡（1.04% p 排第 22 但人均 €1,388 居第 8）属跨境 GDP 稀释，而爱尔兰 2025 年人均名义研发实质暴跌 -21.69%（€1,669 → €1,307）叠加医药抢出口推高 GDP 形成“分子分母双杀”。结构上 非企业研发（0.76%）追平美国（0.77%）并高于日（0.73%）、中（0.60%），距 3% 门槛（仅 6 国达标）缺口约七成、距美日韩中差距 93.8%–134.8% 均源自企业部门；东欧追赶国相对增速亮眼（克 +271%、波 +234%）但欧盟首尾人均绝对差额反由 €1,465 扩至 €2,072。

### 证据与报道范围

2025 数据属 e/p 临时估计且名义研发总额仍增至 4,220 亿欧元，/爱尔兰政府部门为保密掩码，投入强度不可外推科研产出质量。未独立复算，待外部核验。

Eurostat SDMX/TSV 原表 [rd_e_gerdtot](https://ec.europa.eu/eurostat/api/dissemination/sdmx/2.1/data/rd_e_gerdtot?format=TSV)（2015–2025）与 nama_10_gdp；Eurostat ddn-20261208-1、OECD MSTI 2026、德国 Stifterverband（2026-11-05）及爱尔兰 CSO BERD。

---

<a id="r457"></a>

## 457 · Eurostat `rd_p_persocc`（2025 全 27 国）显示欧盟全职科研人员十年激增 +44.3% 至 226 万 FTE、企业占比 56.8%，为何 2025 企业研发扩编骤然失速、德法意波又如何剧烈分化？

Gemini 报告，全量复算 Eurostat 2026 年 12 月 7 日更新的科研人力库（`rd_p_persocc` 2025 全 27 国）、人头数库（`tsc00003`）、劳动力占比库（`rd_p_perslf`）与 12 月 8 日研发经费公报（2025 欧盟 GERD `4,220 亿欧`、占 GDP `2.23%`），并交叉欧盟 JRC《2026 欧盟工业研发投资记分牌》（12-14）、欧委会《2026 欧洲创新记分牌》（EIS 2026, 07-09）、《SRIP 2026》、OECD MSTI 与 WIPO GII 2026 发现：第一，确立中美欧“人海反超 vs 企业失速”的头版核心矛盾：① **欧盟全职研究员总量（`226 万 FTE`）已大幅领先美国（OECD MSTI 2023 终值 `173.31 万 FTE`，高出逾 `42 万`）**，但落后于中国（2024 折合约 `318 万 FTE`）；更致命的是**企业端逆转与支出断层**：欧盟企业部门（BES）研究员 `128.4 万` 仍逊于美国 `~132 万`，且 JRC 12-14 记分牌证实 2025 财年欧盟头部企业研发支出增速骤降至 **`+1.1%`**（与 `rd_p_persocc` 2025 BES 人力增速骤放缓完全互证），远逊美国企业 **`+8.8%`**（ICT 与软件领跑）；② **德国传统支柱裁研是核心拖累**：2025 德国企业研发支出下滑 **`-1.2%`**，欧盟汽车研发降 **`-3.4%`**（大众集团裁减/削减 `-7.7%`、大陆集团缩减 `3,000` 研发岗）、化工暴跌 **`-10.0%`**（巴斯夫等重估收缩），仅靠制药健康与能源软件苦撑。第二，拆穿东欧与南欧科研扩容背后的政策套利与外包悖论：① **证伪“波兰高校注水论”**：波兰过去 6 年高达 **`97.3%`** 的研究员增量来自私营企业（BES），主因美欧科技巨头近岸工程中心落户（Google/Microsoft/Intel/Cisco）叠加最高 **`200%`** 研发薪资抵免（`Ulga B+R`）与 `5% IP Box`；② **意大利 `-10.8%` 企业泡沫退潮反例**：2017–2019 激进 `50%` 增量税抵催生大量常规工艺申报泡沫，2020 预算法收紧并严查合规后 BES 六年缩水 `8.4 千 FTE`，倒退回高校占优（HES `41.0%` vs BES `39.1%`）；③ **中东欧“高 BES% 外包悖论”**：匈牙利 BES 占比高达 **`65.4%`**（全欧第 3、超德法丹）、波兰 `57.7%`，但在 EIS 2026 仍仅列三四梯队——研发工时记在东欧子公司，核心专利与高附加值许可费却归属美德瑞母公司总部（波兰税务局 2026 年底正密集稽查转让定价与税抵自相矛盾）；反观北欧—荷比卢“创新引领者”中 `<750 人` 高成长科创企业占比从 `34.7%` 升至 `42.6%`。第三，排清四大研发统计暗礁：① **FTE vs HC（人头数）近四成鸿沟**：2023 年欧盟研究员人头数高达 **`298.84 万人`**，比 FTE（`215.56 万`）高出 **`+38.6%`**，而 2025 年 HC 按法定日历须待 `t+20 月`（2027-08）才公布；② **就业人口标准化彻底重排欧洲座次**：欧盟均值 `10.2 FTE/千就业人口`，**瑞典、芬兰、丹麦、比利时以 `15–21 FTE` 稳居全欧第一梯队**（远超美国 `10.63`），德国仅 `11.7` 逊于法/荷/奥/葡（`13–14`），总量前五的西（`8.8`）/波（`8.7`）/意（`7.4`）均低于欧盟均值；③ 揭示《弗拉斯卡蒂手册 2015》对在读博士生（带薪雇员 vs 奖学金抽样）与软件工程师研发边界在税抵国引发的“重分类噪声”；④ 注明 2025 数据系 `t+11` 暂定初值（`p`/`e`，次年 8 月终值常调 `±0.5–1.5 pp`）及境内执行口径（`rd_p_persocc`）与总部合并财报（JRC 记分牌）的边界。

### 证据与报道范围

2025 属 `t+11` 初值（HC 人头数待 2027-08），美中 2025 分部门 FTE 暂缺，境内执行与总部财报口径有别。未独立复算，待外部核验。

Eurostat [`rd_p_persocc`](https://ec.europa.eu/eurostat/databrowser/view/rd_p_persocc/default/table?lang=en)（12-07）、[`tsc00003`](https://ec.europa.eu/eurostat/databrowser/view/tsc00003/default/table?lang=en)、[`rd_p_perslf`](https://ec.europa.eu/eurostat/databrowser/product/page/rd_p_perslf)、[R&D Expenditure 2025 `1203.pdf`](https://ec.europa.eu/eurostat/statistics-explained/SEPDF/cache/1203.pdf)（12-08）& [`rd_esms`](https://ec.europa.eu/eurostat/cache/metadata/en/rd_esms.htm)；EC JRC [2026 EU Industrial R&D Scoreboard](https://joint-research-centre.ec.europa.eu/jrc-news-and-updates/health-energy-and-software-keep-eu-corporate-rd-growing-2026-12-14_en)（12-14）；DG RTD [EIS 2026](https://research-and-innovation.ec.europa.eu/statistics/performance-indicators/european-innovation-scoreboard_en)（07-09）、[Draghi Report](https://commission.europa.eu/topics/competitiveness/draghi-report_en) & [SRIP 2026](https://www.astrid-online.it/static/upload/ec_r/ec_rtd_srip-2026-report.pdf)；OECD [MSTI](https://stats.oecd.org/wbos/fileview2.aspx?IDFile=58d4a7cd-e15d-449f-8012-7cff548b52c5) & [Frascati 2015](http://oe.cd/frascati)；WIPO [GII 2026 CN](https://www.wipo.int/edocs/gii-ranking/2026/cn.pdf) / [US](https://www.wipo.int/edocs/gii-ranking/2026/us.pdf)。

---

<a id="r491"></a>

## 491 · Eurostat/EPO `sdg_09_40`（2025 全 27 国）显示欧盟 EPO 专利申请僵在 152.6 件/百万、芬兰对罗马尼亚相差 285 倍，欧洲创新到底卡在哪、全球竞争格局又发生了何种剧变？

Gemini 报告，全量复算 Eurostat `sdg_09_40`（2025 全 27 国）并直接对接 **2026 年 3 月 24 日《EPO Technology Dashboard 2025》（旧称 Patent Index）、芬兰 PRH、罗马尼亚 OSIM、统一专利法院 UPC、欧委会《第 28 制度“EU Inc.” COM(2026) 320》与《欧洲创新法案 COM(2026) 567》** 发现：第一，**一举爆破“285 倍鸿沟”背后的“诺基亚单企幻觉”与总部税盾扭曲**：① 芬兰 2025 密度飙涨 `+44%` 至 `613.4`（`3,457 件`），经查 PRH 与 EPO 企业榜，**仅诺基亚一企（`2,242 件`, 暴增 `+89%`）就独占芬兰 `64.9%` 份额并贡献了近 `100%` 净增量**（剔除诺基亚芬兰仅 `~215/百万`）；② 虹吸比最高国实为低税小国**马耳他（`2.40x`, IP Box `1.75%`）**与卢森堡（`2.32x`, `4.77%`, 受 OECD BEPS 关联法收紧较 2019 跌 `-121`），塞浦路斯 `1.84x` 第三；③ **改按真实发明人居住地（`INVT`）重排，欧盟创新第一国易主为丹麦（`484.1/百万`）**，芬兰与罗马尼亚（`7.77`）差距从 285 倍骤缩至 **`48.1 倍`**（对丹麦 `62.3 倍`），而全欧盟每年仍净外流约 `1,300+` 件发明权至美/瑞/英总部！第二，直击**欧洲主场全球洗牌（中国首超日本进前三！）与中东欧“离岸研发代工”**：① 2025 全球 EPO 申请首次破 20 万（**`201,974 件`**, `+1.4%`），**中国（`22,031 件`, `+9.7%`）历史性首次超越日本（`21,304`）跃居全球第三、亚洲第一**，韩国 `+9.5%` 紧逼；欧盟 27 国份额萎缩至 `34.0%`（六年年均仅 `+0.55%`），**德国下滑 `-2.2%`（汽车/交通跌 `-1.8%`），全球 Top 25 企业中欧企仅存 7 家**（前四全被三星/华为/LG/高通包揽，微软第 9、宁德时代首进第 10！）；② **中东欧 51%–72% 发明权单向抽离**：罗马尼亚（`72%`）、匈牙利（`53%`）、斯洛伐克（`51%`）本土研发工程师在德/美外资“成本加成”研发中心产出发明，专利权直接划归境外母公司；同时传统欧洲专利覆盖 18 国十年总成本高达 **`55,110 欧`**（27 国 `83,783 欧`），逼迫波兰企业向 EUIPO 申请的商标（`7,829`）是 EPO 专利 `12.6 倍`、罗马尼亚本国专利是 EPO 的 `14.8 倍`！第三，追踪 **2026 欧盟创新三大制度攻坚现状**：① 单一专利（UP）采纳率升至 **`28.7%`**（欧企达 `40.0%`），但游离国实为 **9 国**（3 国拒签 `ES/PL/HR` + 6 国未批 `IE/CZ/HU/SK/EL/CY`）；② 2026-03-18 提出的 **`EU Inc.`（`COM(2026) 320`）** 虽获理事会 10 月定调，但因欧洲议会劳工/税收分歧**已确认推迟至 2027 年**；③ 2026-09-09 提出的**《欧洲创新法案》（`COM(2026) 567`）**拟建 IP 质押融资释放 `102 亿欧/年` 并引入公共采购欧盟偏好。同步排清 2025 暂定 `(p)` 标记、第一申请人截断、EPC 排斥纯软件算法（漏掉爱沙尼亚 SaaS 独角兽）、PCT 进欧 30 个月时滞及 `` 提示。

### 证据与报道范围

2025 为暂定值 `(p)`，缺发明国×申请国双边交叉矩阵，纯软件算法与商业秘密未入 EPO 统计。未独立复算，待外部核验。

EPO [Technology Dashboard 2025](https://www.epo.org/en/about-us/statistics/technology-dashboard-2025)（03-24）、[Press Release](https://www.epo.org/en/news-events/press-centre/press-release/2026/1362106) & [UP Cost Calculator](https://www.epo.org/en/applying/european/unitary/unitary-patent/cost)；Eurostat [`sdg_09_40`](https://ec.europa.eu/eurostat/databrowser/view/sdg_09_40/default/table?lang=en) & [`sdg_09_40_esmsip2`](https://ec.europa.eu/eurostat/cache/metadata/en/sdg_09_40_esmsip2.htm)；PRH Finland [Nokia EPO Growth](https://www.prh.fi/en/presentation_and_duties/uutislistaus/news/2026/epostudyrecordnumberofeuropeanpatentapplicationsfromfinland-nokiabehindthegrowthinapplications.html)；OSIM Romania [Annual Report 2025](https://www.osim.ro/images/imagini2026/Raport-anual-2025-EN.pdf)；UPC [Member States](https://www.unifiedpatentcourt.org/en/organisation/upc-member-states)；EC [EU Inc. `COM(2026) 320`](https://commission.europa.eu/document/download/3e9822aa-8cef-40a1-904e-a53fc68e7265_en?filename=Proposal%20for%20an%20EU%20Inc%20corporate%20legal%20framework.pdf)（03-18）；EPRS [European Innovation Act `COM(2026) 567`](https://www.europarl.europa.eu/RegData/etudes/BRIE/2026/796990/EPRS_BRI(2026)796990_EN.pdf)（09 月）。

---

<a id="r514"></a>

## 514 · Eurostat `sdg_09_30`（2025 全 27 国）显示欧盟企业研发人力仅占劳动力 0.97%、东西欧拉出 10 倍荒漠，2026 年欧洲“从美国抢科学家”与本土企业研发真实战果如何？

Gemini 报告，全量复算 Eurostat `sdg_09_30`（2025 全 27 国）与 2026 年 12 月 8 日研发支出公报（`ddn-20261208-1`），并交叉 **JRC《2026 欧盟工业研发投资记分牌 JRC149281》（12-14）、德国 Stifterverband（11-05）、欧委会 `Choose Europe` 扩容公报（`IP/26/2675`, 12-03）、ERC 2026 Consolidator 放榜（12-10）、Campus France、OECD《ReICO 2026》（09-14）与美国 NCSES 2026** 发现：第一，**三处精准校准并亮出全球差距的冰冷底牌**：① 修正保加利亚企业研发占 `51.1%` 过半、塞浦路斯非营利机构占 `17.0%`、瑞典自 2021 跃升后走平及意大利受 2020 后税收抵免反欺诈整顿 `-0.18 pp`；② **全球对标（12-08 公报 + OECD MSTI + NCSES + JRC）**：2025 欧盟总研发支出 `4,221 亿欧`（占 GDP 反从 `2.25%` 微降至 **`2.23%`**，按 PPP 约 `6,120 亿美元` vs 美中各约 `1 万亿美元`！），**核心短板卡死在企业端——欧盟企业仅出资 `56.7%` 研发经费（对比中国 `79.5%`、韩国 `78.5%`、日本 `77.5%`、美国 `75.0%`！）**；**韩国纯研究员密度（`17.6‰`）已反超欧盟全部研发人员（`16.1‰`），中国企业研发全职人力（`598 万 FTE`）约达全欧盟 `3 倍`！**第二，**引爆两大 2026 年底最新重磅实测——“德国企业研发历史性拐点”与“美欧抢人雷声大雨点小”**：① **德国工业研发首次实质负增长（Stifterverband 11-05 + JRC 12-14）**：2025 年德国企业研发人员逆势减少 **`-1.2%`**，企业研发经费 `929 亿欧` 扣除通胀呈负增长（占 GDP 从 `2.11% → 2.05%`），**2026 年预期再跌 `-1.8%`**；JRC 12-14 更证实欧盟汽车业研发支出同比暴跌 **`-3.4%`**（成为全球唯一研发萎缩的主要地区！）；② **《Choose Europe》美欧抢科学家真实落袋账本（12-03 & 12-10）**：虽欧盟将计划扩至 `18.5 亿欧`（叠各国 `10 亿欧+`）且收到爆发式申请（`MSCA` 创 `21,627` 份、美国申请 `ERC Starting` 从 `58` 激增至 `170` 份），**但真正落袋成行仅停留在“数百人”量级**——**2026-12-10 放榜的 `ERC Consolidator` 309 位得主中仅 `12` 人（`3.9%`）来自美国**，法国 `Choose France` 119 份完整申请中仅批 `46` 人（`41` 人自美），全欧约 30 项新设揽才项目合计仅实际延揽 **`340` 名全球学者**！三大硬锁死穴：欧洲教授薪资比美低 **`40%–60%`**、**OECD `ReICO 2026`（09-14）曝欧洲青年博士深陷短期合同与“非升即走”永久教职荒**，且欧洲缺乏吸纳博士的深厚科技巨头企业蓄水池！第三，拆解欧洲内部极化（荷 `WBSO`/法 `CIR` 税收抵免对企业 R&D 归类的放大效应、波兰外资软件研发扩容、南欧高校强企业空心），同步排清《弗拉斯卡蒂手册》研发人员 ≠ 研究员、高校 FTE 自估偏差、奇数年外推初值误差、劳动力分母扰动及 `` 提示。

### 证据与报道范围

2025 研发人力含初值估算，国际对标跨 2023–2025 最新可得年，欧盟揽才实际到岗与留存待 2027–2028 追踪。未独立复算，待外部核验。

Eurostat [`sdg_09_30`](https://ec.europa.eu/eurostat/databrowser/view/sdg_09_30/default/table?lang=en) & [`ddn-20261208-1` EU R&D €422B](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20261208-1)（12-08）；JRC [2026 EU Industrial R&D Scoreboard `JRC149281`](https://publications.jrc.ec.europa.eu/repository/handle/JRC149281)（12-14）；Stifterverband [German Business R&D Trends](https://www.stifterverband.org/pressemitteilungen/2026_11_05_forschung_und_entwicklung_fue-trendzahlen)（11-05）；EC [Choose Europe](https://commission.europa.eu/topics/research-and-innovation/choose-europe_en) & [`IP/26/2675`](https://ec.europa.eu/commission/presscorner/detail/el/ip_26_2675)（12-03）；ERC [2026 Consolidator Grants](https://erc.europa.eu/news-events/news/erc-2026-consolidator-grants-results)（12-10）；Campus France [Choose France Laureates](https://www.campusfrance.org/en/choose-france-for-science-33-international-laureates-unveiled)；OECD [ReICO 2026](https://www.oecd.org/en/publications/research-and-innovation-careers-observatory-2026_138ed294-en.html)（09-14）；NSF NCSES [R&D 2026](https://ncses.nsf.gov/pubs/nsbsep20261/discovery-r-d-activity-and-research-publications-2)；EC [European Innovation Scoreboard](https://research-and-innovation.ec.europa.eu/statistics/performance-indicators/european-innovation-scoreboard_en)。

---

<a id="r567"></a>

## 567 · Eurostat `htec_emp_nat2`（2025 全 27 国）显示欧盟高科技就业升至 5.1% 却全部由服务业拉动、高科技制造业连续八年钉死在 1.1%，欧洲再工业化为何在工厂端纹丝不动？

Gemini 报告，全量复算 Eurostat 2026-12-10 更新的 `htec_emp_nat2` 与 NUTS-2 区域库 `htec_emp_reg2`/`tgs00039`、官方二位码分类附件 `htec_esms_an_3.pdf` 与 `KS-01-26-066-EN-N`（12-18），并交叉 **爱尔兰 `CSO`（09-24）与 `IFAC`（06-26）、欧洲汽车供应商协会 `CLEPA`（01/09 月）、`Cefic`（01-28）、`ASD Facts & Figures 2026` 及 `ASML` SEC 20-F 年报** 发现：第一，**先纠偏“绝对岗位零增长”误读并挖出更致命的“中高技制造底盘塌陷”与“二位码统计大盲区”**：① 2019–2025 欧盟总就业扩大 `~910 万`，维持 `1.1%` 份额意味着绝对高技制造岗仍有约 `8–15 万` 温和净增（真正失血的是汽车/机械/化工脊梁 **`C_MHTC` 净缩水 `-0.3 pp`，`5.1% → 4.8%`，相对流失 `50–60 万` 工业岗，且 `14/27` 国 `C_HTC` 停滞或倒退**！）；② **核弹级方法学发现（`htec_esms_an_3.pdf`）**：因 EU-LFS 仅按 **NACE 二位码**归集，`htec_emp_nat2` 的 `C_HTC` **仅剩 `C21`（制药）与 `C26`（电子光学）两类**——**空客整机航空航天（`30.3` 归 `C30`）、军工弹药（`25.4` 归 `C25`）、ASML 光刻机（`28.99` 归 `C28`，解释荷兰 `C_HTC` 仅荒诞 `0.6%`！）、动力电池（`27.20`）、风电（`28.11`）与医疗器械（`32.5` 归低技 `C32`！）全部被踢出高科技制造**，而 `KIS_HTC` 却塞进传统影视广播（`J59–60`）与电信客服！EU-LFS 将自 2026 调查年起换轨 `NACE Rev. 2.1`。第二，**直击 2025–2026 欧洲工业现实：芯片撤单、车企裁员十万、医药单核降温**：① **芯片法案落地失速**：英特尔于 `2025-07` 正式取消 `€300 亿` 德国马格德堡晶圆厂与波兰封测厂，Wolfspeed 于 `2025-10-24` 放弃萨尔州 `€25 亿+` 厂；截至 `2026-10` 全欧已记录 `€135.3 亿` 芯片补贴中仅约五分之一对应投产线（台积电德累斯顿待 `2027–2028`）；② **传统工业双线失血**：`CLEPA` 证 `2024–2025` 欧洲汽车供应链宣布裁员 **`10.4 万` 人**（德国汽车就业截至 `2026-06` 单年减 `4.23 万` 跌至 2005 新低），`Cefic` 证化工四年关停 `3,700 万` 吨产能灭 `2 万` 岗；③ **唯一托底引擎生物医药现拐点**：2019–2025 全靠丹（`+0.8 pp`）/爱（`+0.6 pp`）药企拉平全欧均值，但诺和诺德截至 `2026-09` 已全球净裁员 `1.3 万` 人。第三，**解剖“跨国飞地脆弱性 + 中东欧首都四倍孤岛 + 女性东高西低悖论”**：① **爱尔兰 `CSO 2026-09` & `IFAC 2026-06` 铁证**：爱尔兰医药制造就业 `83.5%`、工资单 `87.8%` 属外资，行业 `€4,360 亿` 总资产中 **`85.0%`（`€3,710 亿`）最终归属美国母公司**；全国 `€329 亿` 净公司税 **`87%` 由外企缴纳（前十大纳税户独扛 `56%`）**！② **`htec_emp_reg2`（`12-10`）** 揭开中东欧极端“首都软件孤岛”：布拉迪斯拉发（`14.3%`）、布拉格（`12.9%`）、布达佩斯（`12.7%`）、华沙（`11.5%`）达本国腹地 **`3–4 倍`**，唯独德国呈多中心分布；③ 东欧女性高科技占比（拉 `41.5%`/爱沙尼亚 `39.4%`/匈 `38.7%`）反超荷（`26.3%`）/德（`32.4%`），系高福利西欧女性分流至广义公立 KIS 与中东欧 IT 外包高薪溢价叠加；同步排清 `HRST` 职业口径（`7,480 万`）vs 行业口径、`2021 IESS` 断点及 `` 扰动（`<0.01 pp`）。

### 证据与报道范围

2025 三位码企业端细分就业尚待 SBS 滞后发布，就业与高科技贸易顺差（€324 亿）脱钩，2026 换版 NACE Rev. 2.1 将生断层。未独立复算，待外部核验。

Eurostat [`htec_emp_nat2`](https://ec.europa.eu/eurostat/databrowser/view/htec_emp_nat2/default/bar?lang=en) / [`tgs00039`](https://ec.europa.eu/eurostat/databrowser/view/tgs00039/default/map?lang=en)（12-10）、[`htec_esms_an_3.pdf`](https://ec.europa.eu/eurostat/cache/metadata/Annexes/htec_esms_an_3.pdf)、[`KS-01-26-066-EN-N`](https://ec.europa.eu/eurostat/documents/3859598/24771340/KS-01-26-066-EN-N.pdf/74e61e20-7b4b-259e-9991-441d22bbe021?version=1.0&t=1797593357067)（12-18）& [`ddn-20261006-3`](https://ec.europa.eu/eurostat/web/products-eurostat-news/w/ddn-20261006-3)；CSO Ireland [Pharma Manufacturing 2019–2025](https://www.cso.ie/en/releasesandpublications/fp/fp-pmmii/pharmaceuticalandmedicalmanufacturinginireland2019-2025/keyfindings/)（09-24）& IFAC（06-26）；CLEPA（01/09 月）；Cefic（01-28）& EC CCA（06-29）；ASD `Facts & Figures 2026`；SEC ASML `Form 20-F`。
