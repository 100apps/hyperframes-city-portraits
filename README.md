# 山海之间 · 弧线城市短片

一组可编辑的 HyperFrames 宣传短片。每个镜头沿同一条弧线接续，切镜保留轮廓，云海、水波、纸翼和琉璃反光在各自的弧面上运动。两部短片均为 **20 秒 · 1920 × 1080 · 25 帧/秒**。

![山东篇片尾，山东二字悬在泰山云海和金色晨曦上方](assets/readme/shandong.jpg)

## 作品

| 作品 | 画面 | 入口 |
| --- | --- | --- |
| 山东《山海之间》 | 泰山日出、黄河入海、青岛栈桥、趵突泉、潍坊风筝和博山琉璃 | 仓库默认版本 |
| 上海《顺着江流，看见万象》 | 黄浦江夜色、石库门、小笼包和东方明珠球面 | [上海版提交 `7e9c2f3`](https://github.com/100apps/hyperframes-city-portraits/tree/7e9c2f3dbb93af77bcb0b019c892789d6c0be7d5) |

![上海篇片尾，上海二字与黄浦江的金色岸线](assets/readme/shanghai.jpg)

## 本地预览

需要 Git、Node.js 22.19 或以上版本以及 npm。首次运行需要联网获取 HyperFrames 及页面依赖。

```sh
git clone https://github.com/100apps/hyperframes-city-portraits.git
cd hyperframes-city-portraits
npm run dev
```

用终端显示的本地地址播放。也可以在 HyperFrames 桌面端打开仓库目录。项目自带两版使用的视频、音乐和字体。

如需把上海版和山东版同时打开，可把上海提交检出到旁边的目录。

```sh
git worktree add --detach ../hyperframes-shanghai 7e9c2f3
cd ../hyperframes-shanghai
npm run dev -- --port 3003
```

## 编辑与检查

- `index.html` 定义总时长、片头片尾、段落顺序和配乐。
- `compositions/` 保存镜头剪辑和字幕排版。镜头的 `data-start` 表示在当前段落的起点，`data-media-start` 表示在源素材里的取段位置，单位都是秒。
- `assets/` 包含动态素材和字体。四格素材在各自的镜头里裁成全屏，轮廓通过取景和旋转校准。

在任一版本的目录运行以下命令。

```sh
npm run check
npm run render -- -o city-film.mp4
```

## 素材与字型

短片画面和配乐采用 AI 生成素材。山东篇的地标与工艺参考了 [联合国教科文组织的泰山资料](https://whc.unesco.org/en/list/437/)、[青岛市文化和旅游局的栈桥介绍](https://www.qingdao.gov.cn/zwgk/xxgk/whly/gkml/gzxx/202605/t20260513_10592374.shtml)、[山东河海湿地资料](https://www.forestry.gov.cn/c/www/sdzg/43567.jhtml)、[潍坊风筝工艺资料](https://en.chinaculture.org/a/202404/30/WS66304062a31082fc043c4c27_1.html) 和 [淄博博山琉璃资料](https://wh.zibo.gov.cn/art/2016/2/29/art_273_568993.html)。

中文标题使用[汇文明朝体（符号修正版）](https://github.com/bosswnx/huiwenmincho-improved)的字体子集，项目内附 [CC0 授权文本](assets/fonts/CC0-HuiwenMincho.txt)。
