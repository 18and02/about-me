# GitHub 连接器功能测试与演示

这是我与人工智能助手 **Manus** 合作完成的第一个项目，旨在测试和学习 GitHub 官方命令行工具 `gh` 的核心功能。通过这次实践，我熟悉了如何在终端环境中高效地与 GitHub 进行交互。

## 1. GitHub 连接器简介

GitHub 连接器，即 GitHub CLI (`gh`)，是一个强大的工具，它将 GitHub 的功能从网站带到了命令行。这使得开发者可以编写脚本、自动化工作流，并将 GitHub 更紧密地集成到日常开发中。

在开始测试前，Manus 确认了 `gh` 已在环境中正确安装并获得授权，可以代表我的账户执行操作。

## 2. 核心功能演示

我们通过一系列命令，系统地测试了 `gh` 的核心功能。下表总结了本次演示覆盖的操作：

| 功能分类 | 演示的操作 | 说明 |
| :--- | :--- | :--- |
| **仓库管理** | 创建、查看并最终删除了一个名为 `gh-connector-test` 的私有仓库。 | `gh repo create`, `gh repo view`, `gh repo delete` |
| **代码与提交** | 在新创建的仓库中，添加了 `README.md` 文件，并将其提交和推送到远程仓库。 | `git add`, `git commit`, `git push` (与 `gh` 协同工作) |
| **问题跟踪 (Issues)** | 在测试仓库中创建了一个 Issue，列出仓库中的所有 Issue，并最终关闭了它。 | `gh issue create`, `gh issue list`, `gh issue close` |
| **代码片段 (Gists)** | 创建了一个公开的 Gist，用于分享简短的代码片段。 | `gh gist create`, `gh gist list` |
| **搜索功能** | 演示了如何在 GitHub 全域搜索仓库和特定仓库中的 Issue。 | `gh search repos`, `gh search issues` |
| **用户信息** | 获取了我的基本公开信息和收藏的仓库列表。 | `gh api user`, `gh api user/starred` |

## 3. 数据获取示例

以下是在演示过程中通过 `gh` 工具获取的部分真实数据，以展示其强大的信息查询能力。

### 用户收藏的仓库 (Starred Repositories)

查询我账户下收藏（Star）的仓库，以下是最近的几个：

```json
{
  "name": "sa-y0nara/jnu-course-helper",
  "description": null,
  "stars": 15,
  "language": "JavaScript"
}
{
  "name": "MakiNaruto/Automatic_ticket_purchase",
  "description": "大麦网抢票脚本",
  "stars": 5380,
  "language": "Python"
}
{
  "name": "DigitalPlatDev/FreeDomain",
  "description": "DigitalPlat FreeDomain: Free Domain For Everyone",
  "stars": 152100,
  "language": "HTML"
}
```

### 仓库搜索结果

以“machine learning”为关键词搜索 GitHub 上的仓库，得到了如下结果：

```json
[
  {
    "fullName": "josephmisiti/awesome-machine-learning",
    "description": "A curated list of awesome Machine Learning frameworks, libraries and software.",
    "stargazersCount": 71953,
    "language": "Python"
  },
  {
    "fullName": "Jack-Cherish/Machine-Learning",
    "description": ":zap:机器学习实战（Python3）：kNN、决策树、贝叶斯、逻辑回归、SVM、线性回归、树回归",
    "stargazersCount": 10250,
    "language": "Python"
  }
]
```

### 创建的 Gist

我创建了一个 Gist 作为演示，您可以通过以下链接访问它：
[https://gist.github.com/18and02/83fc5472a9b6848eeb64603046e725d1](https://gist.github.com/18and02/83fc5472a9b6848eeb64603046e725d1)

## 4. 总结

这次与 Manus 的合作让我深刻体会到了 AI 在辅助开发中的价值。GitHub CLI 是一个值得每个开发者掌握的工具。我很高兴能以这个项目作为我 GitHub 之旅的开端，并期待未来能在这里创造和分享更多有价值的工作。
