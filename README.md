# 化州字典 2.0.21

化州文（化州话）字典 App：查字音、看字形、按词语校连读变调。纯本地运行，零权限，不联网。

**下载：[化州字典 2.0.21 APK](https://github.com/don5lean3don4/huazhou-dict/releases/download/v2.0.21/huazhou-dict-2.0.21.apk)**

- 包名 `cn.dld.fayin`｜versionCode 41｜versionName 2.0.21
- 签名与 2.0.2 起一致，可直接覆盖安装，笔记与修改都保留
- 大小 2.62 MB｜SHA-256 `4f8473c8259fc4ee63a95f88d7ad9f457d1bdf2faae0dfc9a6324bc6bc3fd6c3`

## 这一版改了什么

**语料同步输入法 v9.24.0：第二批多音字按词义分读 + “上”反向规则**

- 语料 34,599 条，575 条读音更新（581 字次）：
  - 长：cháng 按 cean 2/3 位置规则（长短 `cean3-din5`、延长 `im3-cean2`、长江 `cean3-gang4`）；zhǎng=`zean5`（长大 `zean5-dai3`、校长 `hao3-zean5`、成长 `sem3-zean5`）
  - 数：shù=`sou1`（数学 `sou1-hat3`、数量、数据）；shǔ=`sou5`（倒数 `dou5-sou5`、数一数二、数落、屈指可数、要数、数着）
  - 传：chuán 按 cin 2/3 位置规则（传说 `cin3-sit1`、宣传 `srin4-cin2`）；zhuàn=`zin1`（传记、自传、外传、水浒传、左传、列传、纪传体、传动 `zin1-don3`）
  - 藏：zàng=`zong3`（西藏 `srae4-zong3`、藏族、藏语、藏文、青藏、宝藏）；cáng 固定 `cong2`（藏书 `cong2-si4`、隐藏、收藏、珍藏），词首也不升 3 调
  - 当：dāng=`dong4`（当然 `dong4-in2`、应当、当时、相当）；dàng=`dong1`（当铺 `dong1-pou1`、正当 `zem1-dong1`、适当、上当、便当、行当）
  - 应：yīng=`eng4`（应该 `eng4-koi4`、应当、应有）；yìng=`eng1`（应用 `eng1-yon3`、反应、应力、接应、何应钦、应城）
  - 少：shào=`siu1`（少爷 `siu1-ye3`、少年、少女、少林、少校）；shǎo=`siu5`（多少 `do4-siu5`、减少、少数、至少、少见）
- **上改为反向规则**：单字读 `sean2`；多字词词首读 `sean2`、第二字及以后读 `sean3`（上海 `sean2-hoi5`、马上 `ma2-sean3`、上上下下 `sean2-sean3-ha2-ha2`）
  - `上楼` sean2-lau2、`楼上` lau3-sean3 现在按“上”反向规则自然成立，不再单列例外
- 字典变调函数同步：打开变调开关时，“上”按位置归一到 sean2/sean3，“藏”cáng 归一 cong2；`nosandhi` 只留 `重量`
- 2/3 调通则与重量例外保持，全表码字零错配、2/3 调校验零违规
- 例：长短 `cean3-din5`、长大 `zean5-dai3`、数学 `sou1-hat3`、倒数 `dou5-sou5`、传说 `cin3-sit1`、传动 `zin1-don3`、西藏 `srae4-zong3`、藏书 `cong2-si4`、当然 `dong4-in2`、当铺 `dong1-pou1`、应该 `eng4-koi4`、应用 `eng1-yon3`、少爷 `siu1-ye3`、多少 `do4-siu5`、上海 `sean2-hoi5`、马上 `ma2-sean3`

## 2.0.20 版更新（历史）

- 语料同步输入法 v9.23.9：更、种、重（重量=`con2`）、几、里、行、干、只按词义分读，349 条读音更新
- 重量加入不变调例外

## 2.0.19 版更新（历史）

- 语料同步输入法 v9.23.8：2/3 调位置规则（多字词词首 3 调、第二字起及单字 2 调）
- 例外：上楼 sean2-lau2、楼上 lau3-sean3
- 形补入 yem2/yeng2；变调表 562 字 / 606 对

## 2.0.18 版更新（历史）

- 自创字组按 1 形/2 形分开显示
- 字形区只保留 1 形、2 形两个主要字形（18,624 个）

## 2.0.17 版更新（历史）

- 恢复「自创字组」显示；字形区只保留 1 形、2 形两个主要字形
