# 化州字典 2.0.8

化州文（化州话）字典 App：查字音、看字形、按词语校连读变调。纯本地运行，零权限，不联网。

**下载：[化州字典 2.0.8 APK](https://github.com/don5lean3don4/huazhou-dict/releases/download/v2.0.8/huazhou-dict-2.0.8.apk)**

- 包名 `cn.dld.fayin`｜versionCode 28｜versionName 2.0.8
- 签名与 2.0.2 起一致，可直接覆盖安装，笔记与修改都保留
- 大小 2.44 MB｜SHA-256 `22e838359254574114225f4678ff0e88bbc392b2b742e2adfc9adee5ecf8e87e`

## 这一版改了什么

**1. 「好」的两读彻底分开**

- `hou5` = 普通话 **hǎo**（三声）：好人、你好、好事、好久
- `hou1` = 普通话 **hào**（四声）：爱好、好奇、好客、好战

按意义逐词分调，14 个读 hào 的词由 `hou5` 改为 `hou1`：

- 好为人师、好逸恶劳、好高骛远
- 好奇、好奇心
- 爱好、爱好者
- 好恶、好战、好客、好动
- 喜好、嗜好、偏好

「好色」原本就是 `hou1`，未动。含「好」的词共 149 条：`hou5` 134 条、`hou1` 15 条。

**2. 字条页普通话标成 `hǎo / hào`**

查「好」不再只写一个 `hǎo`，两个读音都列出来；普通话拼音搜 `hao` / `hǎo` 也能命中，不会因为标了两个读音而漏搜。

**3. 顺手修了 3 条缺声调的坏码**

- 睇医生：`tae5-ei-sang4` → `tae5-ei4-sang4`
- 返到屋企：`fang5-dou1-ouk-kei2` → `fang5-dou1-ouk4-kei2`
- 而家几点：`en-ga4-gei4-dean5` → `en2-ga4-gei4-dean5`

这三条原来音节码缺了声调数字，词卡会走回退字形。

## 校验

- `aapt2 badging`：versionCode 28 / versionName 2.0.8，包名 `cn.dld.fayin`
- `aapt2 dump permissions`：零权限
- v1 / v2 / v3 签名均通过，证书 SHA-1 与 2.0.x 系列一致
- 全量数据扫描：33,549 条词，无缺音节、无词长/字形长度错位
- Chromium 实跑：爱好 `oi1-hou1`、好奇 `hou1-kei2`、好客 `hou1-hat1`、好战 `hou1-zin1`、你好 `nei2-hou5`、好色 `hou1-seik4`；「好」字条显示「共 2 个读音 · 普通话 hǎo / hào」，无 JS 报错

## 截图

| 好奇 hou1-kei2 | 「好」字条 hǎo / hào |
| --- | --- |
| ![好奇](screenshots/hao_ci.png) | ![好字条](screenshots/hao_detail.png) |

## 安装注意

- 直接覆盖 2.0.7 即可，数据保留
- 如果回到 2.0.1，那版是 Debug 签名，要先卸载
- 荣耀/华为等机型可能弹「未验证应用提醒」，选「仍然安装」；App 本身零权限

## 版本说明

详细变更见 [化州字典-2.0.8-说明.md](化州字典-2.0.8-说明.md)；旧版见 [2.0.7 说明](化州字典-2.0.7-说明.md)。
