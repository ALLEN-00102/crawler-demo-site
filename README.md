# 爬虫演示站（Crawler Demo Site）

一个纯静态站点，用于爬虫教学演示：页面含视频、可下载文件，以及可供脚本抓取的文章列表、详情页和结构化 JSON 数据。

## 目录结构

```
crawler-demo-site/
├── index.html              # 首页：视频画廊 + 文章列表 + 下载区
├── robots.txt              # 爬虫抓取规则
├── sitemap.xml             # 站点地图
├── articles/
│   ├── post-1.html         # 文章详情页
│   ├── post-2.html
│   └── post-3.html
├── assets/
│   ├── style.css          # 样式
│   ├── videos/            # 演示视频（mp4）
│   └── files/             # 可下载文件（txt / csv）
└── data/
    └── articles.json       # 结构化文章 / 视频 / 下载链接数据
```

## 可供爬虫抓取的内容

- **视频**：首页 `figure.video-card > video[src]`
- **文章列表**：首页 `article.article-item`，含标题、分类、日期、标签、摘要与详情链接
- **详情页**：`articles/post-*.html`，含标题、正文、标签、相关链接
- **结构化数据**：`data/articles.json`，可直接解析为 JSON
- **资源链接**：下载按钮 `a[download]`、`robots.txt`、`sitemap.xml`

## 本地预览

直接用浏览器打开 `index.html` 即可；或在目录内运行：

```bash
python3 -m http.server 8000
# 浏览器访问 http://localhost:8000
```
