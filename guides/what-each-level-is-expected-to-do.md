# What Each Software Engineer Level Is Expected to Do

A level is a statement about three things: the scope of the problems an engineer owns, how much direction the engineer needs, and how far the engineer's influence reaches. Coding skill grows across levels, but it stops separating one level from the next after senior.

The table uses Google and Meta codes as the reference. The [mapping guide](how-levels-map-across-companies.md) converts them to other companies.

## Expectations by level

| Stage | Reference levels | Scope | Autonomy | Influence |
|---|---|---|---|---|
| Entry | L3, E3 | A well-defined task | Works from a clear specification, with regular review | Own code |
| Mid | L4, E4 | A feature, end to end | Plans own work and asks for help when blocked | Code reviews for teammates |
| Senior | L5, E5 | A project or problem area for one team | Turns an unclear goal into a plan | The whole team, including its design choices |
| Staff | L6, E6 | A problem that spans several teams | Finds the problem as well as the answer | Several teams, without managing them |
| Senior staff | L7, E7 | Technical direction for an organization | Sets direction for one to three years | An organization of many teams |
| Principal | L8, E8 | A product line or division | Chooses which problems the company should solve | Executives and the wider company |

## What changes at each step

- **Entry to mid.** The engineer stops needing a task list. A mid-level engineer receives a feature and returns it finished, tested, and released.
- **Mid to senior.** The engineer starts to handle ambiguity, which means goals that arrive without a defined solution. A senior engineer also raises the output of the team through design reviews and mentoring.
- **Senior to staff.** The work moves across team boundaries. A staff engineer makes decisions that last for years and completes most work through other people. This is the hardest step at most companies, and many engineers choose not to take it.
- **Staff and above.** Each further step widens the scope: from several teams, to an organization, to the company.

## One problem at four levels

A checkout service fails about 40 times a day because a downstream payment call times out.

| Level | A typical response |
|---|---|
| Entry | Fixes the timeout value after a senior engineer points to the cause |
| Mid | Finds the cause, adds a retry with a limit, and adds an alert |
| Senior | Redesigns how the team's services call the payment system, and writes the design document |
| Staff | Notices that five teams have the same failure, and gets them to agree on one shared client library |

The problem is the same in every row. The level shows in how much of the surrounding system the engineer takes responsibility for.

## How to use this before an interview

Interviewers assign a level by matching answers to these expectations. A candidate for a senior role should therefore choose stories with senior scope: a project owned for a team, an unclear goal, and a measured result. A story about a single well-defined task signals a lower level, however well the task was done.

## Go deeper

- [Grokking Staff Engineer Interview](https://www.designgurus.io/course/grokking-staff-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do) teaches the scope, judgment, and influence that staff interviews measure.
- Lesson: [Senior and Staff Engineers](https://www.designgurus.io/course-play/grokking-staff-engineer-interview/doc/senior-and-staff-engineers?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do), in Grokking Staff Engineer Interview
- Lesson: [Choosing Which Problems to Work On](https://www.designgurus.io/course-play/grokking-staff-engineer-interview/doc/choosing-which-problems-to-work-on?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do), in Grokking Staff Engineer Interview
- Lesson: [Describing Scope on a Resume and to Recruiters](https://www.designgurus.io/course-play/grokking-staff-engineer-interview/doc/describing-scope-on-a-resume-and-to-recruiters?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do), in Grokking Staff Engineer Interview
- [Grokking Modern Behavioral Interview](https://www.designgurus.io/course/grokking-behavioral-interview?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do) shows how to build stories that carry the right scope.
- The [Staff Engineer Interview](https://github.com/design-gurus/staff-engineer-interview) repository compares senior and staff expectations in more detail.
- Free article: [Staff engineer vs senior engineer: scope, expectations, and interview bar](https://www.designgurus.io/blog/staff-engineer-vs-senior-engineer?utm_source=github&utm_medium=repo&utm_campaign=software-engineer-levels&utm_content=guides-what-each-level-is-expected-to-do)
