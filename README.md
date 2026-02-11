# ⚙️ Quant Config UI

**让量化策略参数配置变得简单** — 粘贴 Schema，自动生成图形界面，拖一拖就改参数。

🔗 **在线体验:** [https://david-ma-quant.github.io/quant-config-ui/](https://david-ma-quant.github.io/quant-config-ui/)

## ✨ 功能

- 📝 **Schema 驱动** — 定义一次，自动生成滑块/开关/下拉菜单
- 🎛️ **可视化调参** — 不用改代码，拖滑块就能调策略参数
- 📤 **多格式导出** — YAML / JSON / Python dict 一键复制
- 🔒 **纯前端** — 无需后端，数据不上传，隐私安全
- 📱 **响应式** — 手机也能用

## 🚀 使用方式

### 方式一：在线使用（推荐）
直接打开 [在线版](https://david-ma-quant.github.io/quant-config-ui/)，粘贴你的 Schema 即可。

### 方式二：本地运行
```bash
git clone https://github.com/david-ma-quant/quant-config-ui.git
cd quant-config-ui
# 任意 HTTP 服务器
python -m http.server 4000
# 打开 http://localhost:4000
```

## 📝 Schema 格式

```yaml
# 组名:
#   label: "显示名称"
#   fields:
#     参数名:
#       type: int/float/bool/string/select
#       range: [最小值, 最大值]    # int/float 可选
#       step: 步长               # 可选
#       default: 默认值
#       options: ["选项1", "选项2"]  # select 类型必填
#       label: "中文名"
#       description: "说明"

strategy:
  label: "📊 策略参数"
  fields:
    lookback_days:
      type: int
      range: [1, 60]
      default: 14
      label: "动量回看天数"
      description: "计算动量因子的历史天数"
```

## 🎯 适用场景

- 量化策略回测参数调整
- 多因子模型权重配置
- 风控参数管理
- 任何需要频繁调参的 Python 项目

## 📄 License

MIT

---

Made with ❤️ by [david-ma-quant](https://github.com/david-ma-quant)
