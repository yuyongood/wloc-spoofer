# WLOC Spoofer - iOS 虚拟定位工具

**最方便的 iOS 虚拟定位快捷指令 + Cloudflare Worker 服务**

无需越狱，一键切换虚拟位置，支持苹果地图、高德地图。

## 🚀 快捷指令（推荐，最方便）

### wloc 设置地理位置
[![下载快捷指令](https://img.shields.io/badge/下载快捷指令-蓝色?style=for-the-badge)](https://www.icloud.com/shortcuts/a82717d8fdad4e6280866fcf911173f7)

**用法**：
- 在苹果地图 / 高德地图选点 → 共享 → 选择「wloc 设置地理位置」

### wloc 清理恢复位置
[![下载快捷指令](https://img.shields.io/badge/下载快捷指令-绿色?style=for-the-badge)](https://www.icloud.com/shortcuts/f42632d406504f24a2cd163af4fe012f)

**用法**：
- 直接运行即可恢复真实定位

**特性**：
- 自动 GCJ-02 → WGS84 坐标转换
- 支持短链自动跳转
- 操作极简，无需打开复杂界面

## 🛠 技术实现

- **前端**：iOS 快捷指令
- **后端**：Cloudflare Worker (`wloc-worker.js`)
- **部署**：Cloudflare Pages + Workers

## 项目结构

- `src/` → 源代码
- `functions/` → Cloudflare Pages Functions
- `wloc-worker.js` → 核心 Worker 逻辑

## 如何贡献

欢迎提交 PR 改进坐标转换精度、增加更多地图支持等。

---

**Made with ❤️ for iOS 用户**
