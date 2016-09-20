Our team uses [Zenhub](https://www.zenhub.com/), an agile project management tool for GitHub, to plan and prioritize the work we do. GitHub provides a great [issue tracking tool](https://github.com/features#issues) embedded into each repository, but it falls short when it comes to project management. ZenHub allows us to [organize our issues into epics](https://www.zenhub.com/blog/working-with-epics-in-github/), stories, and tasks, which we then use to create Kanban sprints directly in the GitHub UI.

![kanban_board](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/kanban_board.png)

Discussions around solutions happen in the comments of the corresponding issue. This helps us track and follow the conversations our team has around each issue. It also vastly increases the transparency of our work for any interested parties, including our management.

![issue_comments](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/issue_comments.png)

With the help of a few bots, all this activity gets cross-posted into our #logistics-wizard channel on [Slack](https://slack.com/). This helps all team members stay up-to-date with everyone's work at their own discretion. We use a GitHub, ZenHub, and custom GitHub wiki webhook to power these bots.

![slack_notifications](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/slack_notifications.png)

Our development is organized around 2-week sprints. The sprints convert to Milestones in GitHub. All sub-projects use the same milestones, they are all sync'ed automatically. The ability to sync Milestones has been missing in ZenHub but [thanks to this project](https://github.com/Jimdo/github-sync-labels-milestones), a [configuration file](https://github.com/IBM-Bluemix/logistics-wizard/blob/master/repository-config.json) and a [Travis build](https://github.com/IBM-Bluemix/logistics-wizard/blob/master/repository-config.json), we can simply update the configuration file and have the milestones synchronized.

[Next Step: Design](./Design)

### Tools

- [GitHub](https://github.com/join)
- [ZenHub](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd?hl=en-US)
- [Slack](https://slack.com/create)
  - [GitHub Slackbot](https://github.com/integrations/slack)
  - [ZenHub Slackbot](https://www.zenhub.com/blog/zenhub-slack/)
  - [GitHub Wiki Slackbot](https://github.com/jakepeyser/github-wiki-slack-notifier)