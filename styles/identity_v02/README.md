# 《アイデンティティ》｜103 期 9 月度 · Live 08

项目负责人于 2026-12-27 确认两张正面全身设定，12-28 确认慈的 G 版画风。**仅供团队私有仓内部制作、校对，不公开分发，不作为训练许可。**

| 人物 | 正面定稿 | 校对重点 | Flow 原词 |
| --- | --- | --- | --- |
| [大沢瑠璃乃](<../../characters/rurino/identity/identity.json>) · 151 cm | [C · JPEG](<../../characters/rurino/identity/front.jpg>) | 奶油金盘发、短鬓、青蓝眼、粉色发结及方坠 | [底稿 B](<../../characters/rurino/identity/base_prompt.txt>) → [C 精修](<../../characters/rurino/identity/front_prompt.txt>) |
| [藤島慈](<../../characters/megumi/identity/identity.json>) · 160 cm | [M01 银白版 · PNG](<../../characters/megumi/identity/front.png>) | 栗棕盘发、两束长鬓、紫眼、蓝白发结，袖口和裙前共八枚银白方坠 | [M01](<../../characters/megumi/identity/front_prompt.txt>) → 本地校色 |

![双人正面比高，画左瑠璃乃，画右慈](<lineup.png>)

## 按用途选图

- [比高表](<lineup.png>)只比较身高。镜头里两人会换位，不可按表中左右认人，也不要镜像发饰。
- [衣装合表](<costumes.png>)与[脸部合表](<faces.png>)是两张正身的无字原像素裁片，左瑠璃乃、右慈，不是新画的人设。前者用于原画衣装槽，后者用于双人试画的脸型、发髻槽。两者都不规定姿势。
- [慈 T02 · G](<T02_G.png>)只取细彩线、发束、肤色、受光和舞台空气感。其[日文原词](<T02_F_prompt.txt>)对应 **Flow 底稿 F**，输入依次为慈 M01 银白版、姿态草图。G 是本地修绘结果，不是另一次生图；不照搬手势、花瓣、站位或机位。

[素材目录](<../../catalog.identity_v02.json>)按仓库根目录记录文件、SHA-256、输入顺序、底稿和修订。`local-only` 只为追溯，不随仓提供。两张人设使用 Flow nano2，申请 2:3；画风底稿申请 16:9。站点素材、模型、实录、旧稿与对照图均不入仓。

```bash
git lfs pull --include='characters/*/identity/**,styles/identity_v02/**'
```
