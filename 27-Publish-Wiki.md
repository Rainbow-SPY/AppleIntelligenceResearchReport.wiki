# 将本压缩包发布到 GitHub Wiki

本包的 Wiki 根目录包含 `Home.md`、`_Sidebar.md`、`_Footer.md` 和各个 Markdown 专题。GitHub Wiki 有独立的 Git 仓库。[^30][^31]

## 第一次发布

1. 在公开仓库的 **Settings → General → Features** 中开启 Wiki。
2. 在仓库 **Wiki** 标签下创建并保存初始 `Home` 页面。
3. 将 Wiki 仓库克隆至电脑：

```bash
git clone https://github.com/OWNER/REPO.wiki.git
cd REPO.wiki
```

4. 将 ZIP 内的**全部 `.md` 文件**解压到这个目录的根部，替换原有 `Home.md`。
5. 提交并推送：

```bash
git add .
git commit -m "Add sysdiagnose and Apple Intelligence wiki"
git push
```

将 `OWNER`、`REPO` 换成实际仓库所有者和仓库名称。[^30]

## 目录说明

| 文件 | 用途 |
|---|---|
| `Home.md` | Wiki 首页 |
| `_Sidebar.md` | 各页面右侧的导航 |
| `_Footer.md` | 页面底部导航 |
| `01-*.md`—`27-*.md` | 独立专题页面 |

站内链接采用 GitHub Wiki 支持的 `[[Home|首页]]` 语法。所有流程图使用 `mermaid` 语言代码块，GitHub Wiki 原生支持 Mermaid。[^32][^33]

## README 与 Wiki 的分工

- **主仓库 `README.md`**：保留完整研究论文。
- **Wiki**：术语、字段索引、资格规则、真实日志、常见问题和开发文档。
- **论文升级时**：更新对应专题页面，并保持原始字段路径及证据时间可追踪。


---

[[Home|返回首页]] · [[22-Field-Index|字段索引]] · [[26-References|全部参考文献]]

## 参考文献

[^30]: [Adding or editing wiki pages — GitHub Docs](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages)
[^31]: [Creating a footer or sidebar for your wiki — GitHub Docs](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki)
[^32]: [Editing wiki content — GitHub Docs](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content)
[^33]: [Creating diagrams — GitHub Docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)
