# 地图动效工厂 Map Motion Studio

手机优先、可添加到主屏幕的 PWA 地图路线动效工作台。

## 当前功能
- 手机优先响应式界面、PWA 安装配置
- Leaflet 地图预览，标准/暗黑/清爽/极简四种底图
- Nominatim 地点搜索、OSRM 驾车路线
- 路线动画播放、进度控制、镜头跟随
- 浏览器本地 WebM 动画导出
- 无需 API Key 的低频个人体验配置

## 部署到 GitHub Pages
1. 登录 GitHub，新建公开仓库，例如 `map-motion-studio`。
2. 上传本目录所有文件到仓库根目录。
3. 打开仓库 Settings → Pages。
4. Build and deployment 选择 `Deploy from a branch`。
5. Branch 选择 `main`，目录选择 `/ (root)`，保存。
6. 等待发布完成，打开 GitHub Pages 提供的 HTTPS 地址。
7. Android Chrome：右上角菜单 → 安装应用/添加到主屏幕。
8. iPhone Safari：分享 → 添加到主屏幕。

## 注意
- 需要通过 HTTPS 或 localhost 访问才能安装 PWA。不要直接双击 index.html。
- 地点搜索使用 Nominatim 公共实例，路线使用 OSRM 公共演示端点，均不保证无限量或长期 SLA。
- 当前路线规划仅使用 OSRM driving profile。界面中的步行/骑行选项暂未接入对应路由引擎。
- 地图瓦片有各自使用政策，必须保留地图署名。OSM 瓦片政策：https://operations.osmfoundation.org/policies/tiles/
- WebM 导出由浏览器 MediaRecorder 完成，手机兼容性不同；iPhone Safari 可能不支持此 WebM 导出。当前导出的是独立动画卡片，不是地图底图录屏。
- PWA 页面壳可缓存，地图、地点搜索和路线仍需网络。
