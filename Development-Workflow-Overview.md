The GiveWP development team works in an agile workflow that is iterative, interactive, and transparent through ZenHub. The goal is to release usable code more frequently with  continual testing along the way. 

**To get started you must:**

1. Have a ZenHub account
2. Install the Chrome or Firefox extension
3. Ask to be added to GiveWP ZenHub team

Once you're up and running with ZenHub you will see additional features available in GitHub such as the [Boards](https://github.com/WordImpress/Give/#boards) and [Reports](https://github.com/WordImpress/Give/#reports). If you don't see them you may need to check if you've added the extension properly.

### Navigating Repositories

There are more than 30+ individual public and private repositories within the GiveWP product ecosystem. Some of these repos are public and some are private. Each has the following files which serve distinct purposes:

1. **README.md** -This file provides a basic understanding of the repo and high level setup instructions. The main purpose is to serve as a general pointer to additional instructions and information within the Wiki (if applicable).
2. **CONTRIBUTING.md** - General contribution guidelines for the _public_. This may point to specific wiki sections that are relevant to the audience.
3. **Wiki** - Written mainly for contractors and the development team. The Wiki is intended to help inside and outside developers understand the _internal_ project workflow within GitHub + ZenHub.

## Agile Concepts in GitHub

The following will provide clarity to interchangeable terms between the agile development and GitHub. 

### Sprints → Milestones

Sprints are a fixed length of time during which an agreed-upon chunk of work is completed and ready to be shipped. 

- **Sprints are mirrored in GitHub with Milestones**
- **Once a sprint begins, issues should remain fixed**

### Epics → Epics

Epics are essentially just big issues (for example, “Donor Screen Redesign” would be an Epic, while "Change button color" would be an issue within that Epic. Think of it as a top-level issue that includes all subtasks for completing that higher issue.

Epics have  flexible scopes. Subtasks can be added, edited, and removed as needed. In contrast to Sprints, Epics are not necessarily related by time. It can take several Sprints to complete an Epic, and that's okay!

### User Stories → GitHub Issues

Within this workflow, issues (user stories) are the main task-tracking system used to log bugs and scope out new features. Issues provide a place to talk about the amazing we're you're building. Issues should always be written in the [[suggested format|Issues]].

### Product Backlog  → GitHub issues without a Milestone

The backlog includes, well, pretty much everything. The backlog is ordered vertically by each issue's priority.

The backlog is a collection of issues containing everything from half-baked feature ideas, things we might do in the future, technical work, bugs, and anything else. 

**Make a habit of getting stuff out of your head, and into GitHub.** That said, we do regular backlog reviews and if we feel an issue is never going to get done or is not valid anymore then it may likely get closed. 

**All issues will be closed with an explanation as to why it was closed.** If you don't agree with an issue's closure then feel free to express why in that issue. They're easy to reopen. 

### Sprint Backlog  → GitHub issues with a Milestone

The sprint backlog contains the work the team has committed to tackling in a given Milestone. Issues here should be estimated, include detail, and have a Milestone attached. They are vertically arranged by priority in this pipeline.

**When a team member is ready for a new task, they simply filter the board by Milestone, then drag issues from the Backlog to the In Progress pipelines.**
