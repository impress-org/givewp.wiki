As we move towards the agile workflow, we should ensure that each part of the pipeline is serving a singular purpose so we're not duplicating efforts. Here's how I see the different parts working together:
The Parts of Our Pipeline
Issue - represents a goal
Commit - represents a single step in pursuit of a goal
Pull Request - represents a proposed solution to a goal
Prefixes - indicate type and scope of a change
Milestone (Sprint) - represents a timeboxed effort towards a group of goals
ZenHub Board - indicates current status of goals in relation to one another
ZenHub Story Points - indicate complexity of achieving a goal
ZenHub Epic - indicates progress towards a multi-part goal
ZenHub Release - indicates progress towards a product release
GitHub Label - indicates action needed from fellow team members
A New Purpose for Labels
Regarding GitHub labels, it seems like many of our labels are now duplicating the purpose of the prefixes. While labels can be helpful for filtering, we can get the same functionality from searching in:title feat or in:title fix to view only features or bug fixes for example. So there's no need to add a redundant label on top of a prefix.
Instead, I propose that we use labels to request action from fellow teammates. In doing so, we should be able to open the issues at any time and see where help is needed. Examples include:
urgent - signals need for attention from first available team member
needs-feedback - signals need for general team discussion
needs-design-feedback - signals need for design feedback
needs-dev-feedback - signals need for developer feedback
needs-docs - signals need for new documentation
The overall number of labels could be reduced from the current count of 39 to under 10.