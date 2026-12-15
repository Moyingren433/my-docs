# my-docs

基于 MkDocs + Material 主题的课程技术文档站点，使用 GitHub Actions 自动构建并部署到 GitHub Pages。

## 网站地址

https://Moyingren433.github.io/my-docs/

## 目录结构

```
my-docs/
├── docs/
│   ├── index.md
│   ├── about.md
│   ├── guide.md
│   └── api.md
├── .github/
│   └── workflows/
│       └── deploy.yml
├── mkdocs.yml
└── README.md
```

## 本地运行

```bash
python -m pip install mkdocs-material
mkdocs serve
```

## 部署方式

推送到 `main` 分支后，GitHub Actions 自动执行 `mkdocs build`，并把 `site` 目录发布到 `gh-pages` 分支。