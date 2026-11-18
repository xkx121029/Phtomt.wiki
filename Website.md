# 官网与下载站

`website/` 是项目官网与下载页：Vue 3 单页应用 + Express 内容 API。

## 结构

| 路径 | 作用 |
|---|---|
| `views/DownloadView.vue` | 下载页 |
| `src/lib/downloadRank.js` | 下载源排序（按实测速度择优） |
| `src/lib/downloadSource.js` | 下载源解析（GitHub / Gitee） |
| `server/routes/download.js` | 版本与下载数据接口 |
| `server/routes/admin.js` | 后台数据维护 |
| `server/config.js` | 运行配置（端口、数据源） |
| `.env.example` | 环境变量样例 |

内容 API 说明见仓库 `website/API.md`。

## 数据从哪来

官网不自己造版本数据：版本号、发布时间、体积、下载地址都来自发布记录（GitHub / Gitee Release），由服务端拉取并缓存，前端只做展示与排序。

排序原则：GitHub 与 Gitee 都是外链，**按实测首字节时间择优**，不写死优先级；某个源不可达时自动回退到另一个。

## 部署

- 前端静态页由 `.github/workflows/site-pages` 发布；
- 内容 API 单独部署，需要配置 `.env`（参考 `.env.example`）；
- 后台维护入口需鉴权，不要暴露在公网匿名访问。

## 本地开发

```bash
cd website
npm install
npm run dev        # 前端
npm run server     # 内容 API
```

## 注意

- 下载页不要直链 Actions artifact（需要鉴权且会过期），走官方 API 或 Release 资源；
- 版本数据缺失时应显示“暂无”，不要回退到写死的旧版本号；
- 站点改动不要引入新的第三方统计脚本，隐私口径与主应用保持一致。
