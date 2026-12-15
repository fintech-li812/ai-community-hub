# 上传与使用指南

本仓库公开，欢迎分享作品、学习资料、科研设想和开源项目。可从[首页](README.md)进入九个板块查阅正式收录的资料，也可在[已有投稿](https://github.com/fintech-li812/ai-community-hub/issues)中查看讨论与待整理的条目。

## 方式一 · 发 Issue 投稿

适合第一次使用 GitHub、分享链接或附上少量资料。全程可以在网页完成。

1. 登录 GitHub，打开[投稿入口](https://github.com/fintech-li812/ai-community-hub/issues/new/choose)，选择「分享资料或观点」「提交作品或实践」或「推荐开源项目」。
2. 在标题填名称，在正文填所属板块、简要介绍、作者或来源，以及链接或附件。例如「Papers｜一份关于 Agent 评测的论文导读」。
3. 把附件拖进正文编辑区，或使用编辑器的上传功能。如果遇到格式或大小限制，请贴公开下载链接，也可走下方 PR 流程。[GitHub 附件说明](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)
4. 点击 **Create** 或 **Submit new issue**。提交后可在该 Issue 补充信息、回复反馈。维护者审核通过后会整理到对应板块。

## 方式二 · 用 Pull Request 归档

适合把文档原文件放进仓库，或直接补充目录、修订内容和更新开源收藏。

1. 在[仓库首页](https://github.com/fintech-li812/ai-community-hub)点 **Fork → Create fork**，得到自己名下的副本。
2. 在副本中进入目标板块，点 **Add file → Upload files** 上传文件。如果仅分享链接，可以打开该板块的 `README.md`，点铅笔图标编辑对应小节。
3. 给文件起一个容易搜索的名字。多个文件属于同一个作品时，可以放到同一个子文件夹。为资料补充一句简介和来源，并在板块索引中加上链接。
4. 点击 **Commit changes** 保存到自己的副本。如上传页提供新建分支的选项，可将本次提交放到新分支。
5. 返回[原仓库的 Pull requests](https://github.com/fintech-li812/ai-community-hub/pulls)，点击 **New pull request → compare across forks**，把目标设为本仓库的 `main`，来源选自己的 Fork 和刚提交的分支。填写说明后点击 **Create pull request**。维护者审核并合并后，文件才会进入正式目录。

网页上传到仓库的单文件上限为 **25 MiB**。PDF、DOCX、PPTX、XLSX、CSV、Markdown 和图片等可以用原格式归档。大型数据集、视频或模型权重请在条目里提供公开链接，并注明格式与大小。[GitHub 网页上传说明](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository)

## 投稿示例

| 要分享的内容 | 建议板块 | 简介可以怎么写 |
| --- | --- | --- |
| 一篇论文的阅读笔记 | Papers | 注明论文原文、发表年份、核心问题和自己的理解 |
| 一份本地模型部署 PPT | Engineering | 说明系统与硬件、适用读者、部署步骤和可复现结果 |
| 一个开源可视化框架 | Awesome Projects | 附原仓库、许可证、适用场景，以及亲测的一个优点 |
| 一份 AI 竞赛作品复盘 | Competitions | 介绍作品目标、分工、验证结果和答辩经验 |

## 提交前检查

- 确认有权公开分享。转载或推荐优先用原文、官方页面或原仓库链接，并标注作者和来源。
- 投稿前去除密钥、个人信息和未获授权的数据或比赛材料。
- 检查目录和已有 Issue，重复资源可以直接补充到原条目。
