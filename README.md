# 方块美学库 · MC 建筑美学收录站

一个只收「贴合原版审美、风格统一、不花哨」的 Minecraft 建筑美学资料站。

## 板块

- **模组收录**：6 条建筑装饰向 Vanilla+ 模组（Chipped / Macaw 全家桶 / Supplementaries / Handcrafted / Rechiseled / Twigs）
- **材质与光影**：4 条（Complementary Reimagined / Faithful 32x / Dramatic Skys / Fresh Animations）
- **建筑参考图鉴**：乡村小屋 / 中世纪 / 现代日式 三种风格的模组组合 + 配色 + 光影搭配方案
- **来源标准**：全站数据的可靠性分级与收录门槛

## 数据可靠性

所有下载量、更新时间、支持版本均来自 **Modrinth 官方 API**，核实于 2026-07-18。
下载渠道只走一手来源：Modrinth（首选）/ CurseForge（备选）；MC百科仅用于查中文资料；转载站一律不收录。

## 本地运行

纯静态页面，无构建步骤：

```bash
# 方式一：直接用浏览器打开 index.html

# 方式二：本地服务器（需要 Node.js）
npm run dev -- --port 7100
# 打开 http://127.0.0.1:7100/
```

## 部署

`index.html` 位于仓库根目录，可直接用于 GitHub Pages（Settings → Pages → 从 main 分支根目录发布）。

## 交互功能

- 全局搜索（模组 + 材质光影）
- 模组分类筛选（纹理 / 外装 / 室内 / 细节）
- 风格图鉴 Tab 切换
- 导航滚动高亮、回到顶部
