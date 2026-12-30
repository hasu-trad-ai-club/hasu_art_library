# 莲之空传统AI部 · 通用美术库

跨镜头复用的角色、服装、画风、场景和道具由本仓维护。单镜布局与正式原画归 [103 期作品工程](<https://github.com/hasu-trad-ai-club/event_record_anime_103>)，通用提示词归 [工具链](<https://github.com/hasu-trad-ai-club/hasu_pipeline->)。

**103 期冬服 v02 · 六人人设已确认。** 五官和线色参考剧场版，发型、发饰及制服按 103 期。仅供团队内部制作；人设确认不代表某个镜头已通过，也不授予公开转载许可。

[正脸](<styles/winter_v02/portraits.png>) · [斜面与纯侧](<styles/winter_v02/faces.png>) · [正身比高](<styles/winter_v02/lineup.png>) · [背身](<styles/winter_v02/backs.png>) · [无字合影](<styles/winter_v02/cast.png>) · [素材目录](<catalog.json>)

| 校对卡 | 身高 | 设定图 | 着重检查 |
| --- | ---: | --- | --- |
| [日野下花帆](<characters/kaho/winter/identity.json>) | 155 cm | [四视图](<characters/kaho/winter/sheet.png>) · [正脸](<characters/kaho/winter/head_front.png>) | 正面两枚兔耳夹、黑中筒袜 |
| [乙宗梢](<characters/kozue/winter/identity.json>) | 167 cm | [四视图](<characters/kozue/winter/sheet.png>) · [正脸](<characters/kozue/winter/head_front.png>) | 本人右侧高马尾、山茶与流苏 |
| [村野さやか](<characters/sayaka/winter/identity.json>) | 157 cm | [四视图](<characters/sayaka/winter/sheet.png>) · [正脸](<characters/sayaka/winter/head_front.png>) | 耳下低双马尾、浅蓝发带、左颈痣、米杏开衫，不用 105 期披发 |
| [夕霧綴理](<characters/tsuzuri/winter/identity.json>) | 171 cm | [四视图](<characters/tsuzuri/winter/sheet.png>) · [正脸](<characters/tsuzuri/winter/head_front.png>) | 星夹画左二右三、手套与黑过膝袜 |
| [大沢瑠璃乃](<characters/rurino/winter/identity.json>) | 151 cm | [四视图](<characters/rurino/winter/sheet.png>) · [正脸](<characters/rurino/winter/head_front.png>) | 单一高分缝、两层蓝尖、单侧虎牙 |
| [藤島慈](<characters/megumi/winter/identity.json>) | 160 cm | [四视图](<characters/megumi/winter/sheet.png>) · [正脸](<characters/megumi/winter/head_front.png>) | 胸前两卷、耳后粉色发扣、白短袜 |

**选图**：`front`、`back` 是全身；`head_front` 是独立正脸，不是放大的站姿。`three_quarter` 和 `profile` 分别是斜面和纯侧，鼻尖方向见各人的 [规格记录](<characters/sayaka/winter/spec.json>)。比较身高请看合表，不按单人图的画布高度推算。

**修设定**：按本人目录的 [参考顺序](<characters/sayaka/winter/sheet_refs.json>) 结合 [补画说明](<characters/sayaka/winter/sheet_prompt.txt>) 使用。此顺序只用于补画人设，不是原始生成记录或单镜输入顺序。v01 [指导色卡](<styles/winter_v01/palette.png>) 和 [sRGB 色值](<styles/winter_v01/swatches.json>) 保留供核色，未重新取样。

[对白表情补表 R02](styles/winter_v02/dialogue_r02/README.md) 提供花帆、沙耶香各六种日常表演和可直接引用的单格。**待审**，沿用原冬服定稿。

## 按需下载

```bash
git lfs install
GIT_LFS_SKIP_SMUDGE=1 git clone git@github.com:hasu-trad-ai-club/hasu_art_library.git
cd hasu_art_library
git lfs pull --include='styles/winter_v02/**'          # 六人合表
git lfs pull --include='characters/sayaka/winter/**'  # 单人示例
git lfs ls-files
```

普通克隆在安装 LFS 后会下载当前版本的图。只要文字可跳过 `pull`；要全套人设可用 `git lfs pull --include='characters/*/winter/**,styles/winter_v02/**'`。看到 `version https://git-lfs.github.com/spec/v1` 开头的几行文字，表示本地还是指针。

## 登记一套素材

1. 确认允许在本仓共享。未确认只登记标识和用途，不放原图、派生图或外链凭据。内部审阅不授予公开转载许可。
2. 角色用 `characters/<id>/<costume>/`，视角采用 `front`、`back`、`three_quarter`、`profile`；场景和道具用 `environments/<id>/`、`props/<id>/`。人物自身左右与画面左右分开；不可镜像非对称饰品。
3. 登记来源、修订、父资产、审核人和可用范围。作品按本仓提交锁定版本；不要将角色全身图复制进每个镜头。`review` 表示待审，只有作监批准后才改为 `approved`。
4. 一套设定一个 PR，附改动点及受影响镜头。图片和分层源文件使用小写扩展名，按 [LFS 规则](<.gitattributes>) 跟踪。先检查 `git lfs status`，禁止用强制添加绕过 [白名单](<.gitignore>)。

## 对白表情补表许可

[冬服对白补表 R02](styles/winter_v02/dialogue_r02/README.md) 中贡献者有权许可的原创部分采用 [MITNC-1.0（MIT + No Claude）](LICENSE-MITNC.md)。该许可不涵盖既有冬服定稿、原作角色、外部参考及其他第三方权利。补表仍待美术审核。
## 许可

本仓原创文档、目录与制作文本按 [MITNC-1.1](<LICENSE>)（MIT + No Capture License，SPDX：`LicenseRef-MITNC-1.1`）许可。这是 source-available 许可，不是 OSI 开源许可；完整条款及排除范围见 [LICENSE](<LICENSE>)。

**本许可不覆盖仓内角色形象、原片、参考素材或其他人拥有权利的内容**；这些素材仍归各权利人所有，使用前须另行确认授权。
