The application will be implemented in 8 iterations. Each iteration has a duration of 1 week.

## Timeline

| Iteration | Features                            | 
|:---------:|:------------------------------------|
|     1     | Create models UML    | 
|           | Have the project repository, Wiki Page, Development Plan |
|           | Have a CI on project repository     |
|     2     | A Poll has an end date. No voting allowed after the end date.  | 
|           | Have a CI on project repository     |
|     3     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |
|     4     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |
|     5     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |
|     6     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |
|     7     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |
|     8     | User must authenticate (login) in order to vote.            |
|           | Unauthenticated users cannot vote, and poll detail page has a link to login page. |


### Milestones

| Iteration  | Milestone              |
|:----------:|:-----------------------|
|      1     | Application displays a list of active polls and allows voting on each poll. |
|            | Application shows total "votes" for each choice in a poll. Results are persistent across restart. |
|      2     | Ending date of a poll is enforced.     |
|            | User can easily return to polls list from any page. Does not need to use browser "Back" button. |
|            | If a URL of unpublished poll is entered, user is redirected to polls list page. |
|      3     | Users can login and logout. |
|            | Logged-in users can vote, but allowed only 1 vote per poll.  User can change his/her vote on a poll. |

## Software Process

- Iterative and Incremental Development with 1 week iterations
- Iteration plan with goal, milestones, and tasks updated before start of each iteration
- Project board and Issue Tracker are kept up-to-date and show actual status
- Github Flow to manage development using branches
- Unit testing and code review of all code
- Retrospective at the end of each week. A summary of findings is added to each Iteration Plan.

## Technology and Tools

- Python - programming language for server-side web application.
- Django web framework used for the application.
- Python extensions as needed, such as `python-decouple` to externalize configuration.
- Github as source code repository, issue tracking, and automatic testing.
- Github Wiki for project documents.
- Github Project for backlog, tasks, and work management.
- Pydev IDE (Eclipse) for coding.
- *Add your own technology & tools. You should update this during the project if you add/change your tools.*

## Open Issues

- How to respond to Pull Requests on an individual project?
- Do we have time to add deployment to a cloud service?
