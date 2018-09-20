The GiveWP approach to development can be described as a goal-oriented [agile workflow](https://en.wikipedia.org/wiki/Agile_software_development). We leverage aspects of [Scrum](https://en.wikipedia.org/wiki/Scrum_(software_development)) and [Kanban](https://en.wikipedia.org/wiki/Kanban_(development)) frameworks with a focus on transparency, inspection, and adaptation. The goal is to release usable code more frequently with continual testing along the way.

## Agile Development Principles

The Manifesto for Agile Software Development is based on [twelve principles](https://en.wikipedia.org/wiki/Agile_software_development#Agile_software_development_principles):

1. Customer satisfaction by early and continuous delivery of valuable software
2. Welcome changing requirements, even in late development
3. Working software is delivered frequently (weeks rather than months)
4. Close, daily cooperation between business people and developers
5. Projects are built around motivated individuals, who should be trusted
6. Face-to-face conversation is the best form of communication (co-location)
7. Working software is the primary measure of progress
8. Sustainable development, able to maintain a constant pace
9. Continuous attention to technical excellence and good design
10. Simplicity—the art of maximizing the amount of work not done—is essential
11. Best architectures, requirements, and designs emerge from self-organizing teams
12. Regularly, the team reflects on how to become more effective, and adjusts accordingly

## Give's Take on Agile Development

Each aspect of our agile development workflow serves a specific purpose that moves the team closer to achieving their goals. The list below identifies each aspect of our workflow from start to finish. In some cases agile terms are referred to by different names in GitHub and ZenHub, and those names are noted in parentheses.

### User Stories (GitHub Issues)

Each goal starts with a user story that communicates that goal from the perspective of specific type of user. Issues should always be written in the [[suggested format|Issues]].

Example user stories include:

- As a `<type of user>`, I want `<some goal>` so that `<some reason>`.
- As a donor, I want Apple Pay support so that I can complete mobile transactions faster.
- As an accountant, I want to export quarterly donations so I can import them into bookkeeping software.
- As a developer, I want to disable CSS so I can provide my own custom styles.

### Epics (Collections of GitHub Issues)

Epics represent large, multi-part goals, that are typically too big to implement in a single sprint.

- Epics have flexible scopes. Issues can be added, edited, and removed as needed.
- In contrast to sprints, epics are not timeboxed.
- It can take several sprints to complete an epic, and that's okay!

Epics are essentially just big issues. For example, `epic: improve donor screen UI` would be an epic, while `fix: improve button contrast` would be an issue within that epic.

### Sprints (Milestones)
A sprint represents a timeboxed effort towards a group of goals.

- Once a sprint begins, issues should remain fixed, with exceptions for urgent hotfixes.
- Sprints begin with a sprint kickoff and end with a sprint retrospective.
- Sprints are mirrored in GitHub through Milestones.

### Sprint Backlog (GitHub issues with a Milestone)

The sprint backlog contains the work the team has committed to tackling in a given period of time. Issues in the sprint backlog should include the following:

- Simple, clear user story.
- Steps to reproduce in the case of bugs.
- Granular task list that is updated as progress is completed.
- Estimated number of story points.
- One assignee.
- One milestone.

Issues in the sprint backlog are vertically ordered by priority in the pipeline. When a team member is ready for a new issue, they filter the board by milestone, then drag issues from the `Backlog` to the `In Progress` pipeline.**

### Product Backlog (GitHub issues without a Milestone)

The product backlog includes all issues not assigned in the current sprint. It is ordered vertically by each issue's priority. Issues may include half-baked feature ideas, things we might do in the future, technical work, bugs, and anything else that may be addressed in future sprints.

- Get stuff out of your head and into GitHub. We do regular backlog reviews, and if we feel an issue is never going to get done or is not valid anymore then it may be closed. 
- Provide an explanation for all closed issues. If you don't agree with an issue's closure then feel free to express why in that issue. Closed issues are easy to reopen.

### Story Points

Story points indicate the complexity of achieving a goal.

_Needs detail._

### Commits

Commit messages represent a single step in pursuit of a goal.

_Needs detail._

### Pull Requests

A pull request represent a proposed solution to a goal.

_Needs detail._

### Release

A release indicates progress and velocity of development towards a set of defined goals.

### Labels

Labels indicate action needed from fellow team members to assist in achieving a goal.

With consistent label usage, a team member should be able to open the issues at any time and see where help is needed. Labels will be conistent across all repositories. Do not add your own labels.

Labels include:

- `Epic` - auto-generated label by ZenHub and only used for epics
- `high-priority` - signals need for attention in the next sprint or first availability
- `needs-feedback` - signals need for general team discussion
- `needs-design-feedback` - signals need for design feedback
- `needs-dev-feedback` - signals need for developer feedback
- `needs-docs` - signals need for new documentation
- `urgent` - signals need for immediate attention in the current sprint (reserved for critical bugs that are breaking live sites or features on live sites)