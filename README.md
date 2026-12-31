# 2027 跨年网页 · New Year 2027

一封写给朋友的信，一段倒计时，一场零点以后的烟花表演。纯静态单文件页面，无任何外部依赖，可离线运行。

## 页面流程

| 文件 | 说明 |
| --- | --- |
| `index.html` | 第一页 · 信件首页。点击屏幕任意位置（或按 Enter / 空格）丝滑转场进入倒计时 |
| `countdown.html` | 第二页 · 实时倒计时到 `2027-01-01 00:00:00`（本机时间）。左上角可返回首页；最后 10 秒大数字读秒；零点自动转场到烟花秀；点击屏幕可放烟花 |
| `celebration.html` | 第三页 · 零点以后的烟花表演（2027 新年快乐主视觉 + 开场连发 + 持续烟花秀），点击屏幕可加放一朵；支持 `?name=陈徐` 个性化称呼 |
| `fireworks.html` | 烟花实验室（独立彩蛋）· 6 种花型与 9 种配色的交互式烟花演示，数字键 1–7 切换花型，空格随机一发 |

## 在线访问

开启 GitHub Pages 后访问：<https://fendike.github.io/new-year-2027/>

## 本地预览

直接双击 `index.html` 用 Chrome / Edge 打开即可。

## 部署（GitHub Pages）

1. 推送本仓库到 GitHub（公开仓库）。
2. 打开仓库 `Settings → Pages`。
3. `Build and deployment → Source` 选择 `Deploy from a branch`，Branch 选 `main` / `/ (root)` 并保存。
4. 等待约 1 分钟后访问 `https://<用户名>.github.io/new-year-2027/`。
