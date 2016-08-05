The labeling system is used for issue organization, scoping, and to provide visual context. Each Logistics Wizard service repository must use these labels to tag their issues. For simplifying the process of recreating the labels for a new service, I suggest using [@jvandemo](https://github.com/jvandemo)'s [GitHub Label CLI Tool](https://github.com/jvandemo/copy-github-labels-cli).

![labels_styleguide](https://raw.githubusercontent.com/IBM-Bluemix/logistics-wizard/master/.github/img/labels_styleguide.png)

### Work
**Category**: The type of work that must be performed to address the issue. These issues are only meant for task scoped issues.  
**Color**: Blue (#1919ff)

- *ux* - research, evaluation, or user testing user experience flows of the system
- *visual* - creating mockups, wireframes, or other visual drafts for a user story
- *fed* - front end development
- *back end* - work on one of the service components or integration pieces
- *content* - supporting content for the app or our development story (blog post, slide deck, etc)

### Component
**Category**: The service component(s) related to the issue. These labels can be used for issues of any scope and are encouraged to be included on user story creation.  
**Color**: Green (#198c19)

- *web-ui-service* - node.js client which serves the web app
- *controller-service* - python app that handles and routes most service requests
- *recommendation-service* - caller/callee to the data retrieval services, responsible for analyzing data and triggering recommendations and resultant notifications
- *weather-service* - data retrieval service connecting to the Insights for Weather service
- *social-media-service* - data retrieval service connecting to various social media services

### Scope
**Category**: Context of the granularity of the issue and its origin.  
**Color**: Orange (#ffae19)

- *task* - detailed work item that is directly related to an in-progress story
- *story* - user story that relates directly to an overarching epic
- *epic* - [hill](http://www.ibm.com/design/thinking/keys/hills/) that covers several user stories
- *enhancement* - request for additional functionality, usually needing to be reshaped into a user story
- *bug* - defect in the already delivered solution
- *best-practice* - [developer advocacy demo standard](https://github.com/IBM-Bluemix/developer-advocacy-design-and-development-standards/issues?q=is%3Aissue+is%3Aopen+label%3A%22Advocacy+Design+%26+Development+Standard%22)

### Miscellaneous
**Category**: Various tasks that help organization and provide additional context  
**Color**: Random

- *duplicate* - already covered by another issue and subsequently closed (with mention of the duplicate issue)
- *help wanted* - notes that the assigned user needs help and/or is blocked (only used by delivery team members)
- *invalid* - marks an issue that is not accepted and subsequently closed (with justification)
- *question* - alerts others that there is a question on the issue, detailed in the comments

Inspiration comes from the [Robin dev team's blog post on their tagging styleguide](https://robinpowered.com/blog/best-practice-system-for-organizing-and-tagging-github-issues/)