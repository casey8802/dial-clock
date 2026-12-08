# 圆盘时钟 · 网页版

一个单页面的圆盘时钟看板：本地实时钟 + 可拨动的基准钟 + 5 个世界时钟，全部带昼夜配色，可给每个时区写备注（人名）。数据可在多台电脑之间通过 GitHub 自动同步。

## 在线访问

| 入口 | 地址 | 说明 |
| --- | --- | --- |
| 国内可访问（推荐日常用） | https://dial-clock.app.workbuddy.host/?sharecode=AJ5CG7S63J | 同一份页面，国内网络可直接打开 |
| GitHub Pages | https://casey8802.github.io/dial-clock/ | 仓库托管地址，国内部分网络可能打不开 |

## 数据怎么存

| 场景 | 存储位置 | 说明 |
| --- | --- | --- |
| 网页版（http/https） | 浏览器 localStorage + GitHub 仓库里的 `data.js` | 点一次「☁ 云端同步」填好用户名/仓库/Token，之后每次改人名、改时差都会自动提交，换电脑打开同一网址会自动拉最新数据 |
| 本地文件（双击 index.html） | 同目录 `data.js` | 点一次「🔗 关联 data.js」指定本文件夹，之后改动自动替换文件 |

两个来源都按 `savedAt`（时间戳）取最新，不会用旧数据覆盖新数据。

## 云端同步设置

1. 打开网页，点底部「☁ 云端同步（GitHub）」
2. 填 GitHub 用户名、仓库名（如 `dial-clock`）、分支（`main`）、数据文件（`data.js`）
3. 粘贴访问令牌（Fine-grained Token，只勾这一个仓库的 **Contents: Read and write**）
4. 点「保存并立即同步」

Token 只存在当前浏览器里，不会发到别处。公用电脑上不要填。

## 改代码后怎么更新

```bash
git add -A
git commit -m "update"
git push
```

GitHub Pages 会在一两分钟内自动重新发布。

## 说明

- 昼夜判定：06:00–18:00 为白天（白色表盘），其余时间为夜晚（黑色表盘）
- 基准钟：抓住时针拖改小时、抓住分针拖改分钟，双击表盘回到现在
- 世界钟的 ±h 相对基准钟联动
