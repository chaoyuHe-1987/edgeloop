# 棋盘没边儿 · EdgeLoop

**[▶ 在线试玩 · Play now](https://chaoyuhe-1987.github.io/edgeloop/)**

同一行里，最左边两颗黑子，最右边三颗黑子。黑棋赢了吗？

![九列棋盘，黑子分别位于第八、九、一、二、三列，跨边连成五子](assets/wrap-five.svg)

开启周期边界，最右格的右邻就是最左格。这五颗黑子从第八列起，恰好连成一线。上下边也同样相接。

**第一次玩**　选「五子棋」→ 勾选「周期边界」→ 显示方式选「重复边界」→ 点「开始新局」。可以挑战电脑，也可以和朋友在同一台设备上轮流下。切换到围棋，还能试试跨边提子。

**English**　Play Go or Gomoku against the computer or a friend on the same device. Opposite edges meet. Can you spot the winning line above? Choose **Gomoku → Wrap edges → Repeated edges → New game**.

简体中文 · English · 日本語 · Español · Français

## 本地试玩

解压后双击 `index.html`，用浏览器打开。选择玩法和对手，点「开始新局」。想快速看出周期边界的效果，可以选择五子棋、勾选「周期边界」，并选「重复边界」显示。

## 用 GitHub 网页发布

1. 登录 GitHub，新建公开仓库，建议命名为 `edgeloop`。可以勾选添加 README 初始化默认分支；如果这样做，上传时只需选择下面的 `index.html`。
2. 解压上传包。打开仓库的 **Code → Add file → Upload files**，上传 `index.html` 到仓库顶层。如果没有预先添加 README，也可以一起上传本说明。点击 **Commit changes** 提交到默认分支。ZIP 整包上传不会解压成网页。
3. 打开 **Settings → Pages**，在 **Build and deployment** 下选择 **Deploy from a branch**。选择 `main`（或实际默认分支）和 **/ (root)**，点击 **Save**。
4. 等部署成功后回到 **Settings → Pages**，点击 **Visit site**。如果账号为 `chaoyuHe-1987`、仓库为 `edgeloop`，默认网址是 https://chaoyuhe-1987.github.io/edgeloop/ 。
5. 用手机打开网址，试一次语言切换和落子，再把链接分享给别人。若网页尚未出现，可以到 **Actions** 查看 Pages 部署状态，并检查 `index.html` 是否位于所选分支的根目录。

[GitHub Pages 官方配置说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
