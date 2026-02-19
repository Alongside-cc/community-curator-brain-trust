# Problem Brief: Apprenticeship Matcher

## The Problem
Employers offering apprenticeships struggle to find qualified candidates. Job seekers don't know apprenticeships exist or how to navigate the application process. Workforce development programs spend too much time on manual matching.

## Current State
Apprenticeship postings live in disconnected databases. Candidates self-select poorly because they don't understand qualification requirements. Workforce coaches manually match candidates to opportunities based on imperfect knowledge.

## Proposed Solution
An AI matching tool that takes a candidate's background and goals, compares them against available apprenticeships, and returns ranked matches with plain-language explanations of why each is a good fit — and what gaps the candidate would need to address.

**User flow:**
1. Candidate enters their background (work history, skills, geography, goals) via a short form
2. Tool compares against apprenticeship database
3. Tool returns top 3–5 matches with: fit score, why it matches, what's missing, how to apply
4. Optional: generates a personalized outreach message to the apprenticeship sponsor

## Who Benefits
- **Primary:** Job seekers considering apprenticeships
- **Secondary:** Apprenticeship sponsors (better-matched applicants)
- **Tertiary:** Workforce development organizations (better placement outcomes)

## Success Metrics
- % of matched candidates who apply to at least one opportunity
- Placement rate for candidates who use the tool vs. without
- Time for workforce coaches to complete a match (target: under 10 min)

## Technical Constraints
- Needs access to a current apprenticeship database (source TBD)
- Matching logic must be explainable (not a black box)
- Must handle diverse backgrounds, including non-traditional credentials

## MVP Scope
Static database of 20–30 apprenticeships. Text intake form. Simple match algorithm + Claude-generated explanation. No live data, no account creation.

## About the Author
*[Your name, your connection to workforce development or apprenticeship programs]*
