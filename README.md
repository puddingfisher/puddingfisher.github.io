# puddingfisher 的博客

基于 [Solitude Hugo Theme](https://github.com/everfu/hugo-solitude) 构建的静态博客。

- 站点地址：https://puddingfisher.github.io/
- 内容编辑：[Pages CMS](https://app.pagescms.org)（可视化编辑文章、页面与图片）
- 构建部署：GitHub Actions（推送到 `main` 自动构建并发布到 GitHub Pages）

## 本地预览

> 需要 Hugo v0.164.0 或更高版本（extended）。

```bash
hugo server --buildDrafts
```

访问 http://localhost:1313

## 目录说明

| 路径 | 用途 |
| --- | --- |
| `content/posts/` | 博客文章（Pages CMS 中「文章」） |
| `content/*/_index.md` | 独立页面（关于、友链、装备等） |
| `data/*.yaml` | 特殊页面的结构化数据 |
| `static/media/` | Pages CMS 上传的图片 |
| `themes/solitude/` | Solitude 主题 |
| `.pages.yml` | Pages CMS 编辑配置 |
| `.github/workflows/deploy.yml` | 自动部署工作流 |

## 可视化编辑流程

1. 打开 https://app.pagescms.org 用 GitHub 登录
2. 选择本仓库，即可在「文章」「独立页面」「页面数据」中编辑
3. 保存后 Pages CMS 会自动提交到 GitHub，触发自动部署
4. 也可在 Pages CMS 中点击「部署站点」手动触发工作流
