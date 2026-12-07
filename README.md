# Trackers2 的博客

Hugo + PaperMod + GitHub Actions,发布到 GitHub Pages。

## 写一篇新文章

```bash
./_tools/hugo.exe new content posts/2026/my-post.md
```

文件名用英文(它决定 URL),标题在文件的 title 字段里写中文。

## 本地预览

```bash
./_tools/hugo.exe server -D
```

打开 http://localhost:1313 。改动会热更新,草稿(draft: true)也能看到。

## 发布

```bash
git add -A
git commit -m "post: 标题"
git push
```

推送后 GitHub Actions 自动构建,1-2 分钟上线。

## 目录说明

- `content/posts/`:文章,按年份分子目录
- `content/search.md`:搜索页,`layouts/_default/search.html` 是它的实现
- `layouts/_default/index.json`:搜索索引模板,构建时导出全部文章正文
- `assets/css/extended/zh.css`:中文排版与搜索样式
- `hugo.toml`:站点配置,`baseURL` 以后绑域名只改这里
- `_tools/`:本地 Hugo 可执行文件,不进 git

## 以后要加的东西

- 自定义域名:改 `baseURL`,在仓库 Settings > Pages 里填域名,DNS 加 CNAME
- 评论:在主题里挂 giscus 或 Waline,评论组件位置已预留
