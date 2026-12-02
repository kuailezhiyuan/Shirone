# Shirone 双仓本地环境

- 主题仓：`../shirone-blog`，负责主题代码、构建和运行。
- 内容仓：`../shirone-content`，负责博文、图片、个人数据和 YAML 配置。
- 本地地址：http://localhost:4391/

两个目录都是独立 Git 仓库。`origin` 指向自己的 GitHub 仓库，`upstream` 保留 Shirone 上游。

## 启动

本地开发使用 Node.js 26.13.1 和 pnpm 11.28.2。EdgeOne 构建使用控制台选择的 Node.js 24.18.0。

```sh
nvm use 26.13.1
corepack pnpm install --frozen-lockfile
corepack pnpm dev --host 0.0.0.0 --port 4391
```

在另一个终端中，从主题仓运行：

```sh
nvm use 26.13.1
corepack pnpm content:watch
```

然后直接编辑内容仓。监听器会将保存的文件增量同步给主题仓，Astro 随后热更新。

## 内容唯一来源

- 博文：`../shirone-content/content/posts/`，已迁入 Hexo master 的 28 篇文章。
- 图片和附件：`../shirone-content/public/img/`。
- 站点网址和语言：`../shirone-content/config/site.yaml`。
- 右侧栏：`../shirone-content/config/sidebar.yaml`。
- 单列列表：`../shirone-content/config/post-list.yaml`。
- 头像等个人资料：`../shirone-content/config/profile.yaml`，当前继承原主题默认值。

主题仓里的 `src/content` 等文件是同步副本，请在内容仓修改。`src/user/user-config.ts` 为自动生成文件，不要直接修改。

## 检查与构建

```sh
corepack pnpm content:validate
corepack pnpm content:sync
corepack pnpm content:status
corepack pnpm check
corepack pnpm type-check
corepack pnpm build
```

`check:manifest` 是上游主题开发检查；其中 Markdown 文档和技能链接检查依赖已删除的演示博文，在个人双仓环境中会报告缺失，不能作为本站构建是否成功的判据。本站内容校验、Astro 检查、类型检查和完整构建均已通过。

`dev` 和 `build` 都会先自动同步内容。构建产物在 `dist/`。
文章的 `published` 是日历日期，`publishedAt` 保存原发布时间；两者应落在 Asia/Shanghai 的同一天。

## GitHub Pages

在私有内容仓提交并推送 `main` 后，`Build site for GitHub Pages` 会拉取主题仓的 `main`，打包并将静态文件推到公开仓的 `pages` 分支。公开仓的 `Publish GitHub Pages` 接着发布 `site/`。内容仓的定时任务每小时检查双仓版本，发现单独更新了主题时也会部署。需要立即重建时，可在内容仓的 Actions 手动运行同一个工作流。

构建时才覆盖网址和 `/shirone-blog/` 路径，本地预览仍从根路径访问。发布分支由工作流维护。主题仓的 `Shirone private build to Pages` 部署密钥对应内容仓 Actions 的 `PAGES_PUBLISH_KEY`，其授权范围是这个公开仓库。

## 完整搜索预览

主题的开发模式使用固定的搜索演示结果；真实 Pagefind 搜索请使用构建预览：

```sh
corepack pnpm build
corepack pnpm preview --host 0.0.0.0 --port 4392
```

访问 http://localhost:4392/。4391 继续用于日常写作和热更新；4392 读取最近一次的 `dist/`，修改内容后需要重新构建。

主题同时生成文件名文章地址和数字 permalink。根目录 `pagefind.yml` 的 `glob` 配置只将数字文章地址加入搜索，避免重复结果；关于、友链、项目页也在扫描范围内，是否收录由各页面原生的 Pagefind 标记决定。旧文件名地址依然可访问，此处不修改主题路由源码。
