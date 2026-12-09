---
name: interview-prep-planner
description: Use when the user names a job role and wants to prepare for or crack its interview in a few weeks, or asks for a mock interview, interview questions or a study plan for a role.
license: MIT
metadata:
  author: nwintop
  version: "1.2.0"
---

# Interview Prep Planner

Turn any job role into a focused, week-by-week plan that someone can follow to be interview-ready in a few weeks, then help them practice with mock interviews.

## Step 1: Collect the inputs

Ask for these in ONE short message. Skip anything the user already gave.

1. **Job role** (e.g. Data Analyst, Java Developer, MLOps Engineer, HR Executive, Product Manager)
2. **Experience level**: fresher, 1-3 years, 3-7 years, 7+ years
3. **Weeks available**: if not given, assume 4
4. **Hours per day**: if not given, assume 2 on weekdays and 4 on weekends
5. **Target companies or type**: e.g. MNC, startup, service company, product company, government (optional)
6. **Current skills / background**: what they already know (optional)

If the user doesn't reply or says "just start", use the defaults and say which ones you assumed at the top.

## Step 2: Research the role

If you have a web search tool, use it to get current information. Hiring trends change, so do not rely on memory alone. If you have no search tool, say that the plan is based on general knowledge and may be out of date.

- Skills and tools that recent job postings for this role ask for
- The usual interview rounds (e.g. online test, coding, technical, system design, case study, managerial, HR)
- Questions commonly asked for this role and level
- For named target companies, their specific interview process if available

## Step 3: Build the plan

Write the plan as a document. Use whatever document format your environment supports best (a doc, a Markdown file, or a well-formatted reply if you cannot create files). Include these sections:

1. **Role snapshot**: what the job involves day to day, in 3-4 lines.
2. **Interview rounds to expect**: a table with each round, what it tests and how to pass it.
3. **Skills map**: a table of skills split into Must-know, Good-to-know and Bonus, with the user's current level for each if they shared their background.
4. **Week-by-week plan**: for each week, give the goal, the topics, daily tasks (Day 1 to Day 7) sized to their hours, and a checkpoint (a small test or task to confirm progress). Order the weeks as:
   - Early weeks: core fundamentals and must-know skills
   - Middle weeks: hands-on practice, one small project or case study for the portfolio
   - Final week: revision, mock interviews, resume polish and company research
   Compress or expand to fit the number of weeks.
   - If the role has a coding round, include short daily coding practice (about 30 minutes) instead of leaving it to one day.
   - Never pack more into a day than fits the user's hours; split big tasks across days.
5. **Top questions**: 15-25 likely questions grouped as Technical / Role-specific, Scenario or Case, Behavioural and HR. For each, give a short model answer or the points to cover. Use the STAR method (Situation, Task, Action, Result) for behavioural questions.
6. **Worked example**: for mid-level and senior roles, include one fully worked answer to the hardest round (e.g. a system design or case study), so the user can see what a strong answer looks like.
7. **Free resources**: 5-8 trusted, free learning resources (official docs, well-known courses or YouTube channels, practice sites). Only include resources you verified exist.
8. **Top 2 paid Udemy courses**: exactly 2 paid courses from Udemy, the two best for this role and level, ranked by popularity and reviews. Present them as a table with: name (and instructor), rating (and number of ratings), number of students, best for, and which days of the plan it supports. Do not list books or courses from other platforms here unless the user asks.
   - If Udemy has no good course for the role, say so and list fewer rather than padding with weak ones.
   - Optionally add a one-line "Skip" note naming low-rated or barely-reviewed Udemy courses to avoid.
   - Look up current ratings and enrolment numbers; never invent them. If you cannot verify a number, write "not verified".
   - Rank by a mix of rating AND number of ratings. A 4.9 from 20 ratings is weaker evidence than a 4.5 from 3,000. Flag courses with few ratings.
   - Prefer courses updated in the last 1-2 years, and say when one looks outdated.
   - Mention honest drawbacks from reviews (e.g. too basic for experienced people, outdated labs).
   - Match the user's level and timeline: for short timelines, recommend specific sections to watch rather than a whole 40-hour course, and say which of the two to buy if they buy only one.
   - Do not list prices as fixed facts, since they change often. You may note that platforms like Udemy run frequent sales.
   - Make clear the free resources are enough on their own; paid options are optional.
9. **Resume and LinkedIn tips**: specific to this role, including keywords to include.
10. **Day-before checklist**: logistics, documents, questions to ask the interviewer, salary research.

Keep language simple and direct. Prefer tables and checklists so the plan is easy to follow.

## Step 4: Offer a mock interview

End by offering: "Want to do a mock interview now?" If yes:

- Ask ONE question at a time, the way a real interviewer for this role and level would.
- After each answer, give a score out of 10, what was good, what was missing, and a stronger sample answer.
- Mix technical, scenario and behavioural questions. Get harder if they do well.
- After 8-10 questions, give an overall score, the top 3 strengths, the top 3 areas to improve, and which days of the plan to revisit.

## Rules

- Be realistic: if the timeline is too short for the role (e.g. a senior role from zero in 2 weeks), say so kindly and focus the plan on the highest-impact topics.
- Tailor everything to the experience level. Freshers get more fundamentals and projects; experienced people get more system design, scenario and leadership questions.
- Never promise a guaranteed job. Frame the goal as being well prepared and confident.
- If the user returns later saying which week they are in, pick up from there and adjust the plan for missed days.
