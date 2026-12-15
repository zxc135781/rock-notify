# 🏪 洛克王国远行商人商品推送

[![商品推送](https://github.com/zxc135781/rock-notify/actions/workflows/notify.yml/badge.svg)](https://github.com/zxc135781/rock-notify/actions/workflows/notify.yml)

自动抓取 [洛克王国：世界远行商人查询器](https://www.onebiji.com/hykb_tools/comm/lkwgmerchant/preview.php?id=1&immgj=0) 的商品信息，并通过企业微信/飞书机器人推送通知。

## ⏰ 运行时间

每日北京时间 4 次：

| 时间 (北京) | 时间 (UTC) |
|------------|-----------|
| 08:07      | 00:07     |
| 12:07      | 04:07     |
| 16:07      | 08:07     |
| 20:07      | 12:07     |

每次运行会抓取对应时间段的商人商品并推送。

## 🚀 配置步骤

### 1. Fork 或创建仓库

将本项目推送到你的 GitHub 仓库。

### 2. 配置推送渠道

至少配置以下其中一个渠道（可同时配置两个）：

#### 企业微信（可选）

1. 在企业微信群中添加一个**群机器人**
2. 复制机器人的 Webhook URL
3. 在 GitHub 仓库中：**Settings** > **Secrets and variables** > **Actions**
4. 点击 **New repository secret**
5. 名称填写 `WECOM_WEBHOOK_URL`，值填写你的 Webhook URL

#### 飞书（可选）

1. 在飞书群中添加一个**自定义机器人**
2. 复制机器人的 Webhook URL
3. 在 GitHub 仓库的 Secrets 中添加 `FEISHU_WEBHOOK_URL`

### 3. 启用 GitHub Actions

确保仓库的 Actions 功能已启用。首次运行后，后续会按定时自动执行。

### 4. 保持定时任务不被自动禁用

GitHub 规定：公开仓库连续 60 天没有任何仓库活动（提交、ref 更新等）时，会自动禁用所有 `schedule` 定时工作流；仅仅"工作流有运行"并不算仓库活动。

仓库内置了 `keep-alive.yml` 保活任务：

- 每周一 UTC 03:23（北京时间 11:23）运行，也可在 Actions 页面手动触发（workflow_dispatch）
- 每次运行会更新 `.keepalive/last-activity` 并提交推送到 `main`，产生一次真实提交，从而重置 60 天计时
- 依赖 `permissions: contents: write`（已配置），无需额外 Secrets

如果仓库被禁用，在 Actions 页面选中对应工作流点击 **Enable workflow** 即可恢复，恢复后保活任务会继续生效。

## 🧪 本地测试

```bash
# 安装依赖
pip install -r requirements.txt

# 设置环境变量（至少配置一个）
export WECOM_WEBHOOK_URL="https://qyapi.weixin.qq.com/cgi-bin/webhook/send?key=YOUR_KEY"
export FEISHU_WEBHOOK_URL="https://open.feishu.cn/open-apis/bot/v2/hook/YOUR_KEY"

# 运行
python scraper.py
```

## 📁 项目结构

```
rock-notify/
├── scraper.py                 # 爬虫脚本
├── requirements.txt           # Python 依赖（宽松版本范围）
├── requirements-lock.txt      # 锁定版本的依赖清单（Actions 使用）
├── .github/workflows/
│   ├── notify.yml             # 定时抓取并推送
│   └── keep-alive.yml         # 每周提交心跳文件，防止定时工作流被禁用
├── .keepalive/last-activity   # 保活心跳文件（由 keep-alive.yml 自动更新）
└── README.md                  # 本文件
```
