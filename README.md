# Stop AdsPower Environment

安全关闭 AdsPower 环境的多功能工具，支持 5 种关闭方式确保环境完全关闭。

## 关闭方式

1. **CDP 关闭** - 通过 Chrome DevTools Protocol 优雅关闭浏览器
2. **API 关闭** - 调用 AdsPower API 停止环境
3. **进程终止** - 强制结束 Chrome 和 ChromeDriver 进程
4. **QuickQ 断开** - 自动点击 QuickQ 电源按钮断开 VPN
5. **窗口关闭** - 关闭 AdsPower 主窗口

## 使用方法

`ash
# 关闭默认环境
python stop_adspower_env.py

# 关闭指定环境
python stop_adspower_env.py ######
`

## 功能特点

- **智能端口读取** - 自动读取环境对应的端口文件
- **多层级关闭** - 从优雅到强制，确保环境关闭
- **VPN 断开** - 自动断开 QuickQ VPN 连接
- **文件清理** - 自动删除端口记录文件

## 依赖

`ash
pip install playwright requests
`

## License

MIT