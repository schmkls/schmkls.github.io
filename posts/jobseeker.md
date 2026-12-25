# JobSeeker

Weighted parameter job matching

Job boards filter by keywords. Some candidates care most about things no job board shows, such as founder background, company vision or team culture, and want each of them weighted into the match. On JobSeeker, candidates would define what matters to them and how much, and get jobs ranked by a score against those criteria.

## How it works

Each parameter has three parts:

- **Description:** what the parameter measures.
- **Match criteria:** what the candidate is looking for.
- **Weight:** 1 to 10, how much the parameter counts in the total score.

Candidates start with a few default parameters, such as Location, Role and Salary, and add their own. Some defaults have their own input: Location offers "Remote" or a map picker.

Each job gets a total score and a score per parameter.

## Example

What one candidate's parameters could look like, not platform defaults:

| Parameter | Match against | Weight |
| --- | --- | --- |
| Role | Software engineer, developer, product development | 9 |
| Salary | Over 40,000 SEK gross per month | 5 |
| Location | Within a 40-minute commute of KTH Royal Institute of Technology | 6 |
| Founder domain expertise | Founder has direct, hands-on experience in the problem domain, not just in an adjacent industry | 7 |
| CTO background | Has built and shipped SaaS products before, ideally through at least one full product lifecycle | 6 |
| Culture signals | Team members show drive and curiosity in public: side projects, writing, talks, humour, a non-corporate tone | 5 |

The same candidate could also weight employment type, company type, company vision, founder role, startup experience in the team, engineering team depth, leadership experience and team diversity.

## Competitors

- [Welcome to the Jungle (formerly Otta)](https://www.welcometothejungle.com/): candidates set preferences such as target role, salary, company stage, culture and work style, and an ML engine ranks roles by fit. Closest to JobSeeker, but the weights are implicit, and founder background, CTO track record and team diversity are not match parameters.
- [Teal](https://www.tealhq.com/): job search and career tracking. Gives each job a "Match Score" against the job description, weighted mostly by skills and keywords, not by parameters the candidate defines and weights 1 to 10.
- AI matching tools such as Phenom Fit Score, iSmartRecruit, Affinda and Recruiterflow are mostly built for employers ranking candidates, not for candidates ranking jobs.
