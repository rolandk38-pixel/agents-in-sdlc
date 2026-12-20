---
title: "练习 4 - 监视和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几节练习中，你让 Copilot 云智能体处理了三个不同任务，目标都是改善用户体验并添加功能。云智能体虽然可以异步自主工作，但监视这些任务仍很重要。

你可以使用多种工具管理分配给云智能体的任务，包括 GitHub.com 上的[智能体页面][agents-page]。在这个 mission control 中，可以查看所有带有未关闭拉取请求 (PR) 的智能体任务，了解它执行的操作，甚至为正在进行的会话提供指导。

本课将：

- 探索智能体页面并监视云智能体任务；
- 引导进行中的会话，要求添加额外功能。

## 场景

将任务分配给智能体实现高对比度模式后，团队意识到也可以顺便添加浅色模式。既然正在更新网站样式并添加切换功能，将其一并实现就很合理。现在需要引导智能体，确保它同时添加浅色和高对比度模式。

## 查看 Copilot 云智能体任务

查看当前分配给 Copilot 云智能体的所有任务状态。

1. 打开 [Copilot agents 页面](https://github.com/copilot/agents)。
2. 查看主面板和左侧面板中的任务列表。应能看到你分配给 Copilot 的任务，包括：
   - 为代码库补充文档；
   - 为游戏修改功能生成 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的操作，例如：
   - 从存储库检出代码；
   - 为 Copilot 创建工作环境；
   - 设置 MCP 服务器；
   - 执行完成任务所需的其他步骤。

> [!NOTE]
> 显示的具体步骤会因 Copilot 当前的工作状态和执行方式而异。

4. 同时查看右侧显示的 PR 面板，以便进一步监视 PR 和已更改文件。

## 引导云智能体

查看当前正在执行的任务后，让 Copilot 在实现高对比度模式的同时也加入浅色模式切换开关。

1. 选择与添加高对比度模式相关的会话。具体标题会因 Copilot 使用的名称和当前工作状态而异。

    ![Mission control 中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 监视会话几分钟，直到 Copilot 完成准备并开始实际工作。出现类似以下消息时即可确认。
3. 在 **Steer active session while Copilot is working** 对话框中输入以下提示：

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![智能体页面中突出显示 Steer active session while Copilot is working 对话框的屏幕截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示。
5. 注意 Copilot 会确认收到提示，并将其纳入工作流程。

## 让 Copilot 继续工作

和之前一样，Copilot 会继续处理更新后的任务！发送消息时，它可能正在执行某一步骤；完成当前步骤后，它会将新请求加入工作流程。

这同样需要几分钟，可以利用这段时间回顾已学内容。

## 总结与后续步骤

本课介绍了 Copilot agents 页面，它是监视和引导 GitHub Copilot 云智能体任务的中心位置。通过此 mission control，你可以跟踪所有正在进行和已完成的任务、审查工作内容，甚至在会话进行时调整范围或补充指导。

本课中，你：

- 探索 mission control 和智能体页面，监视云智能体任务；
- 引导进行中的会话，要求添加额外功能。

Copilot 正在完成功能。接下来，开始[迭代 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot agents 页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
