# 莲之空传统AI部 · 通用美术库

跨镜头复用的角色、服装、画风、场景和道具由本仓维护。单镜布局与正式原画归 [103 期作品工程](<https://github.com/hasu-trad-ai-club/event_record_anime_103>)，通用提示词归 [工具链](<https://github.com/hasu-trad-ai-club/hasu_pipeline->)。

**当前版本：冬服审阅稿。** 首批仅有六份文字校对卡和一张由 12 个指导色值排成的色卡；没有角色图、朋友的原稿、官方图或视频。色卡用于沟通，不代替不同光照下的作监判断。

[色卡 PNG · LFS](<styles/winter_v01/palette.png>) · [sRGB 色值](<styles/winter_v01/swatches.json>) · [素材目录](<catalog.json>)

| 冬服校对卡 | 身高 | 着重检查 |
| --- | ---: | --- |
| [日野下花帆](<characters/kaho/winter/identity.json>) | 155 cm | 发夹方向、黑中筒袜 |
| [乙宗梢](<characters/kozue/winter/identity.json>) | 167 cm | 本人右侧高马尾、山茶与流苏 |
| [村野さやか](<characters/sayaka/winter/identity.json>) | 157 cm | 双低束、开衫、左颈痣 |
| [夕霧綴理](<characters/tsuzuri/winter/identity.json>) | 171 cm | 五星、手套与黑过膝袜 |
| [大沢瑠璃乃](<characters/rurino/winter/identity.json>) | 151 cm | 双花、内外层长度 |
| [藤島慈](<characters/megumi/winter/identity.json>) | 160 cm | 胸前两卷、白短袜 |

## 按需下载

```bash
git lfs install
GIT_LFS_SKIP_SMUDGE=1 git clone git@github.com:hasu-trad-ai-club/hasu_art_library.git
cd hasu_art_library
git lfs pull --include='styles/winter_v01/**'
git lfs ls-files
```

普通克隆在安装 LFS 后会下载当前版本的图。只要文字可跳过 `pull`；今后可用 `characters/kaho/winter/**` 选择某人的图。看到 `version https://git-lfs.github.com/spec/v1` 开头的几行文字，表示本地还是指针。

## 登记一套素材

1. 确认允许在团队私有仓内共享。未确认只登记标识和用途，不放原图、派生图或外链凭据。内部审阅不授予公开转载许可。
2. 角色用 `characters/<id>/<costume>/`，视角采用 `front`、`back`、`three_quarter`、`profile`；场景和道具用 `environments/<id>/`、`props/<id>/`。人物自身左右与画面左右分开；不可镜像非对称饰品。
3. 登记来源、修订、父资产、审核人和可用范围。作品按本仓提交锁定版本；不要将角色全身图复制进每个镜头。`review` 表示待审，只有作监批准后才改为 `approved`。
4. 一套设定一个 PR，附改动点及受影响镜头。图片和分层源文件使用小写扩展名，按 [LFS 规则](<.gitattributes>) 跟踪。先检查 `git lfs status`，禁止用强制添加绕过 [白名单](<.gitignore>)。
