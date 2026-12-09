# crazyReMinD.github.io

个人博客：https://crazyremind.github.io/

目录结构参照 [mzlogin/mzlogin.github.io](https://github.com/mzlogin/mzlogin.github.io)：

- `_config.yml`：站点配置
- `_layouts/`、`_includes/`：页面模板
- `pages/`：关于、分类、标签、归档、404
- `assets/css/`、`assets/js/`：样式和脚本
- `_posts/`：文章
- `images/`：文章配图

本地预览需要 Ruby + Bundler：

```
bundle install
bundle exec jekyll serve
```

push 到 main 后由 GitHub Actions 自动构建发布，无需本地 Ruby。
