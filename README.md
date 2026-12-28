# 物理化学 II · 期末模拟考 B / C

手机、平板、电脑均可访问的离线式练习站（纯静态文件）。

**站点地址：** <https://darkraininkbamboo.github.io/26-final-DeepSeek/>

## 内容

- **Mock B**：<https://darkraininkbamboo.github.io/26-final-DeepSeek/mock-b/index.html>
- **Mock C**：<https://darkraininkbamboo.github.io/26-final-DeepSeek/mock-c/index.html>

两套卷子均为 **150 分钟 / 40 题 / 100 分**：

| 部分 | 题型 | 题数 | 分值 |
|---|---|---:|---:|
| A | Single choice 单项选择 | 20 | 20 |
| B | Fill in the blanks 填空 | 10 | 20 |
| C | Short answers 简答 | 6 | 24 |
| D | Integrated problems 综合 | 4 | 36 |

- A、B 自动评分；C、D 按中英对照参考答案自评后，成绩页生成薄弱点诊断。
- 答案只保存在当前浏览器本地（`pc2.mockB.2026.v1` / `pc2.mockC.2026.v1`）。
- 页面为单文件内联 CSS/JS，不依赖外部字体、CDN 或接口，手机端可用 **Question map** 打开题号导航。
- 题目与解析属于静态文件内容，交卷后才在界面显示；请独立完成后查看。

## 到期自动销毁

本仓库 **仅用于这份公开练习站**，不存放私人主副本。到期时间：**2027-01-16 00:00（Asia/Shanghai）**。

到期保护有三层：

1. 页面内守卫：到期后拒绝渲染题目界面、清空 `pc2.mock*` 本地存储，只显示已过期提示；
2. GitHub Actions 定时工作流 `.github/workflows/expire.yml`：到点把 `public/` 内容清空并部署为“已过期”页面，同时尝试把默认分支改写为只含过期提示的孤立提交；
3. 仓库主人可在到期后直接删除本专用仓库，以清除 GitHub 上可能保留的历史对象/缓存。

> 注意：静态页面在到期前无法阻止访问者查看已下载到浏览器的源码；到期工作流由 GitHub Actions 计划任务触发，GitHub 可能延迟数分钟至更久，页面内守卫在客户端到点立即生效。

## 部署

- Pages 来源：**GitHub Actions**（`Deploy exam site` 工作流）。
- 站点目录：`public/`。
- 修改 `public/` 后推送到 `main` 即自动重新部署。
