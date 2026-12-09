# Yaowei Liu Academic Homepage

这是基于 [Academic Pages](https://github.com/academicpages/academicpages.github.io) 的个人学术主页，内容来自英文简历和公开 GitHub 项目。

## 最常修改的文件

- `_config.yml`：姓名、邮箱、GitHub、头像、站点地址等全局信息。
- `_pages/about.md`：主页内容。
- `_pages/research.md`：研究方向和论文列表。
- `_pages/projects.md`：项目汇总页。
- `_pages/cv.md`：网页简历。
- `_publications/`：每篇论文的详情页。
- `_portfolio/`：每个项目的详情页。
- `_data/navigation.yml`：顶部导航。
- `_sass/_custom.scss`：颜色、卡片、间距等自定义样式。
- `files/Yaowei_Liu_CV.pdf`：主页可下载的 PDF 简历。
- `images/profile.jpg`：头像。

## 本地预览

安装 Ruby 和 Bundler 后，在本文件夹运行：

```powershell
npm install
npm run build:js
bundle install
bundle exec jekyll serve
```

然后访问 `http://127.0.0.1:4000`。也可以使用仓库自带的 Docker 配置。

## 发布到 GitHub Pages

1. 在 GitHub 新建仓库 `YWliu040120.github.io`。
2. 将此文件夹中的内容提交并推送到该仓库的默认分支。
3. 在仓库 Settings > Pages 中选择 **GitHub Actions**；项目已包含自动构建和发布工作流。
4. 如果仓库名或账号变化，更新 `_config.yml` 中的 `url` 和 `repository`。

## 内容更新提醒

当前三篇论文都按简历标注为 2027 年投稿、审稿中。收到录用结果后，请及时更新 `_pages/research.md`、`_pages/cv.md` 和 `_publications/` 下对应文件。
