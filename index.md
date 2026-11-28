---
layout: default
title: "如何使用 Nor Canvas 无限画布"
description: "Nor Canvas 是一个托管的 AI 创作工作台。你可以在同一块无限画布上生成图片、整理素材，也可以切换到视频创作台，用不同模型填写参数后生成短视频。"
---

# 如何使用 Nor Canvas 无限画布

Nor Canvas 是一个托管的 AI 创作工作台。你可以在同一块无限画布上生成图片、整理素材，也可以切换到视频创作台，用不同模型填写参数后生成短视频。

网站：[https://norcanvas.com/zh](https://norcanvas.com/zh)

产品名是 Nor Canvas。它基于开源的 Infinite Canvas（MIT 协议）做了托管和积分计费，不是 Infinite Canvas、basketikun 或 canvas.best 的官方产品。

## 1. 打开网站

访问 [https://norcanvas.com/zh](https://norcanvas.com/zh)。首页可以直接「开始使用」或「打开画布」。登录后即可进入工作台。新用户注册会赠送 100 积分，可直接用于创作，能生成几次取决于你选的模型。

![Nor Canvas 中文首页](https://upload.maynor1024.live/file/1795878245236_01-首页.gif)

![首页静态截图](https://upload.maynor1024.live/file/1795878274668_01-homepage-zh.png)

## 2. 积分与定价

中文界面按人民币购买积分。成功的生成和对话会按所选模型与实际用量扣积分，顶部可以随时看到余额。积分有效期 365 天。

当前中文定价页的套餐是：

- 入门积分包：¥39，2000 积分
- 标准积分包：¥99，5000 积分
- 加量积分包：¥360，20000 积分

如果把界面切到英文，定价和结账会按美元显示。

![中文定价页，三个积分包](https://upload.maynor1024.live/file/1795878272539_02-定价.gif)

![定价页静态截图](https://upload.maynor1024.live/file/1795878278313_02-pricing-zh.png)

## 3. 进入工作台，新建画布

登录后打开 [https://norcanvas.com/zh/create](https://norcanvas.com/zh/create)。左侧可以看到「我的画布」「创作」「生图工作台」「视频创作台」「提示词库」和「我的资产」。

点「我的画布」，再点「新建画布」，就会得到一块可以缩放、拖拽的无限画布。画布会自动保存。下面这张是刚建好的「Nor Canvas 1」。

![新建后的空画布 Nor Canvas 1](https://upload.maynor1024.live/file/1795878281578_03-canvas-workbench.png)

## 4. 用生图工作台出图

在左侧点「生图工作台」，或在底部切到「图片创作」。然后：

1. 选择模型。这次实操选的是 `gpt-image-2.6-flare`。
2. 写下提示词，并选好比例和张数。
3. 点发送，等待出图。生成过程中会显示「正在生成…」，完成后可以点开大图预览。

这次用的提示词是「一只橘色橘猫坐在窗台晴天里」，比例 1:1，1 张。大约 1 分 58 秒后出图，结果为 1024×1024。生成会按模型和用量扣积分，顶部余额会相应变化。不同模型和提示词的扣分可能不同，生成前请确认余额够用。

![选择 gpt-image-2.6-flare 并填写提示词](https://upload.maynor1024.live/file/1795878279295_04-image-model-picker.png)

![从选模型、填写提示词到出图](https://upload.maynor1024.live/file/1795878280593_04-生成图片.gif)

![生成完成：橘色橘猫坐在晴天窗台上](https://upload.maynor1024.live/file/1795878280993_05-image-on-canvas.png)

## 5. 把图片插到无限画布

出图后，可以在左侧「我的资产」里找到这张图，再插入当前画布。插进去之后，就能在无限画布上缩放、拖拽，和其他节点一起排版。

![从我的资产插入画布并调整位置](https://upload.maynor1024.live/file/1795878286146_05-插入画布.gif)

![橘猫图已放在无限画布 Nor Canvas 1 上](https://upload.maynor1024.live/file/1795878284880_06-arrange-canvas.png)

## 6. 视频创作（以 magi-2 为例）

如果要做短视频，切到左侧「视频创作台」，或在底部点「视频创作」。选择模型（例如 `magi-2`），填写镜头和动作提示词，再设置清晰度、比例和时长，确认后再点发送。

下面的实操演示了如何选中 `magi-2`，把参数设为 720p、16:9、5 秒，并填入提示词「一只橘色橘猫在窗台走来走去，晴天阳光」。本文只演示到填写参数，没有实际点生成。生成视频同样会按模型和时长扣积分，开始前请先看一眼余额。

![在视频创作台搜索并选择 magi-2](https://upload.maynor1024.live/file/1795878294165_07-magi2-picker.png)

![填写 magi-2 提示词和 720p 16:9 5 秒参数](https://upload.maynor1024.live/file/1795878286496_08-magi2-form.png)

![选择 magi-2 并填写视频参数](https://upload.maynor1024.live/file/1795878291869_06-视频创作-magi2.gif)

## 7. 小结

- 打开 [https://norcanvas.com/zh](https://norcanvas.com/zh)，登录后进入工作台，即可新建无限画布。
- 用「生图工作台」选模型、写提示词即可出图；出图后可以从「我的资产」插入画布，继续编排。
- 「视频创作台」支持包括 magi-2 在内的视频模型，按清晰度、比例和时长设置后再生成。
- 中文界面按人民币购买积分，英文界面按美元结账。成功生成会按模型与用量扣积分。
