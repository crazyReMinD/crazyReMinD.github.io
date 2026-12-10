---
title: 如何发布一篇新文章
date: 2026-12-01 12:00:00 +0800
categories: [技术文档, 本站使用]
tags: [Markdown, 写作规范]
mermaid: true
pin: true
topmost: true
---

在 `_posts/` 目录下新建一个 Markdown 文件，文件名格式为 `年-月-日-英文文件名.md`，push 后一两分钟自动上线。

## 文件开头的写法

```yaml
---
title: 文章标题 # 显示用，写中文
date: 2026-12-01 12:00:00 +0800
categories: [技术文档, 网络] # 第一层是类型，第二层是子类
tags: [Python, 排障]
mermaid: true # 可选：文中有 mermaid 代码块时写 true
topmost: true # 可选：置顶到首页
---
```

文件名里的英文部分就是文章网址，例如 `2026-12-01-how-to-publish.md` 对应 `/posts/how-to-publish/`。

## 分类约定

| 第一层分类 | 放什么 | 第二层举例 |
| --- | --- | --- |
| 技术文档 | 环境、脚本、工具、排障记录 | 网络、Python、工具 |
| 个人感想 | 随笔、总结、读书笔记 | 年终总结、读书 |

## 正文里能用的东西

代码块带语言高亮和一键复制：

```python
def hello():
    print("Hello, world!")
```

写 `mermaid` 代码块直接出图：

```mermaid
graph LR
    PC[办公电脑] --> SW[接入交换机]
    SW --> CORE[核心交换机]
    CORE --> SRV[服务器]
```
