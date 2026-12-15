# 使用指南

## 本地预览

1. 安装 MkDocs 及 Material 主题：

    ```bash
    python -m pip install mkdocs-material
    ```

2. 在项目根目录启动本地预览服务器：

    ```bash
    mkdocs serve
    ```

3. 浏览器访问 `http://127.0.0.1:8000` 查看效果。

## 自动部署流程

1. 使用 Markdown 编写文档内容；
2. 将代码推送到 GitHub 的 `main` 分支；
3. GitHub Actions 自动安装 MkDocs 并构建静态文件；
4. 构建结果自动部署到 `gh-pages` 分支；
5. 通过 GitHub Pages 访问部署后的网站。

## 个人信息

- 班级：计算机科学与技术24计科7班
- 姓名：周权
- 学号：202403050714