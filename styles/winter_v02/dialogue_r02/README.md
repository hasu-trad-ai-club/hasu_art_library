# 冬服对白表情补表 · R02

**待审工作参考。** 花帆与沙耶香各补六种日常反应。原 [冬服 v02 定稿](../../../catalog.json) 继续约束头型、发色、瞳色、饰品、制服和身高。补表提供说话前、说话中、听完后的微小差别。原九格表中夸张、哭喊、大笑等表情仍可用于情绪更强的戏。

先判断角色听到了什么，再选一个动作起点和一个停止点。拍摄的全局参考应与镜头内人物顺序一致。整张六格图用于挑表情，工作流引用单格，避免模型把同一人物重复画进镜头。保留人物本人的左右和发饰方向。

## 选格

每排从左到右，上排在先。格子是原表 512 × 512 的原样区域。下表举的是巴士段的使用场景，一格可以覆盖同一镜中的多帧。两行备用格未进本次 29 组工作流的输入集合。

| 文件 | 动机 | 可观察的变化 | 镜号示例 |
|---|---|---|---|
| [K1](../../../characters/kaho/winter/dialogue_r02/Asa_K1.png) | 听完再答 | 视线稍低，嘴角轻收，给对方说完的时间。 | A02、E23 |
| [K2](../../../characters/kaho/winter/dialogue_r02/Asa_K2.png) | 期待 | 眼角先有笑意，轻声开口。下颌保持原有轮廓。 | A01、D18 前半 |
| [K3](../../../characters/kaho/winter/dialogue_r02/Asa_K3.png) | 回想 | 垂眼，嘴唇自然合拢。不要加泪光或通红脸颊。 | B10 |
| [K4](../../../characters/kaho/winter/dialogue_r02/Asa_K4.png) | 意外 | 视线先追上对方，眉梢小幅上提，短促小圆口。 | C14、C15 |
| [K5](../../../characters/kaho/winter/dialogue_r02/Asa_K5.png) | 挽留 | 微抬下巴，内眉微提，小幅开口。转入请求时收住惊讶。 | C15、C16 |
| [K6](../../../characters/kaho/winter/dialogue_r02/Asa_K6.png) | 闭眼浅笑 | 两眼同时合上，笑容收在一条短弧线上，发梢稍后落定。 | A07、B12、D18 后半 |
| [S1](../../../characters/sayaka/winter/dialogue_r02/Asa_S1.png) | 抬眼 | 坐姿向右上看，刚意识到有人搭话，呼吸停半拍。 | A02、A06、D20 |
| [S2](../../../characters/sayaka/winter/dialogue_r02/Asa_S2.png) | 试探 | 眉峰轻抬，嘴唇微张，礼貌地问一句。 | A03、A08、D19、E22 |
| [S3](../../../characters/sayaka/winter/dialogue_r02/Asa_S3.png) | 迟疑 | 下巴微收，眼神移开后停住，唇线变平。 | C13、D17、E24 |
| [S4](../../../characters/sayaka/winter/dialogue_r02/Asa_S4.png) | 告辞 | 轻轻闭眼点头，保留礼貌的微笑。 | 备用 |
| [S5](../../../characters/sayaka/winter/dialogue_r02/Asa_S5.png) | 平静应答 | 偏侧脸，右视，清楚但克制地说完，随后合口。 | C14、C16、E21 |
| [S6](../../../characters/sayaka/winter/dialogue_r02/Asa_S6.png) | 卸下防备 | 睁眼，头略偏一点，嘴角极小幅度上扬。 | 备用 |

## 本场的三个判断

- 道别后，花帆先喊停，再小声请求。K4 只负责短促的惊讶，K5 接住所剩的请求。眼神与微微探身提供紧迫感。
- 指向空座后再切花帆。D18 由 K2 过渡到 K6，把闭眼笑留在句尾。下一个自我介绍镜 E23 睁眼亲近，避免重复上一拍。
- 站坐改变时单独校对视线。花帆橘发、绿色眼睛和薄荷色发夹不能影响沙耶香的蓝眼、低双马尾及发带。明显侧脸用轮廓与唇线人工判断，自动口部测量可能跨到鼻尖。

### 日野下花帆

[来源、绘制提示词和文件校验](../../../characters/kaho/winter/dialogue_r02/expressions.json) · [整表](../../../characters/kaho/winter/dialogue_r02/sheet.png)

![日野下花帆对白表情工作参考](../../../characters/kaho/winter/dialogue_r02/sheet.png)

### 村野沙耶香

[来源、绘制提示词和文件校验](../../../characters/sayaka/winter/dialogue_r02/expressions.json) · [整表](../../../characters/sayaka/winter/dialogue_r02/sheet.png)

![村野沙耶香对白表情工作参考](../../../characters/sayaka/winter/dialogue_r02/sheet.png)

## 来源与取用

根据冬服定稿的正脸、斜面与原 R04 表情参考，用内置 ImageGen 补绘。本次核实 12 个单格逐像素对应两张总表，10 个已在巴士 R02 流程中按文件散列引用。外部原参考仅记录素材标识和散列。[本次清单](catalog.json) 与定稿目录分开维护。

补表中贡献者有权许可的原创部分采用 [MITNC-1.0](../../../LICENSE-MITNC.md)。既有冬服定稿、原作角色和外部参考保留原有权利。补表的美术审核状态为待审。

在美术仓根目录按需获取 LFS 对象。

~~~bash
git lfs pull --include="characters/kaho/winter/dialogue_r02/**,characters/sayaka/winter/dialogue_r02/**"
~~~
