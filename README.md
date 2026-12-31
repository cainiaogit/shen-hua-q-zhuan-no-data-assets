# 神话Q传图片资源

《神话Q传》复刻版的公开图片资源仓，只放图片，不放代码与数据。
游戏通过 jsDelivr CDN 钉版引用：`https://cdn.jsdelivr.net/gh/cainiaogit/shen-hua-q-zhuan-no-data-assets@<commit>/<path>`
目录结构与原版站点路径一致（image/、images/、game/）。

`public/`：游戏 public/ 图片类素材镜像（诺基亚机身/导航/桌面/壁纸图、歌曲、Fusion Pixel 字体），页面经 jsDelivr 钉版引用，改动须同步推本仓并更新游戏 src/cdn.ts 钉版。客户端 JS/CSS 不进本仓（ket 2026-12-31 定），style.css 由游戏服下发。
