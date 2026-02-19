# Alongside Workforce Development Program
## "Build With Claude" — Two-Track Cohort Model

*Created: 2026-02-19*
*Status: Program Design Draft*
*Author: David Cobb, Alongside.ai*

---

## The Pitch (for Workforce Development Authorities)

AI is the biggest workforce disruption since the internet. Most training programs teach people to use AI tools. We teach people to **build with AI and build for each other.**

Two cohorts learn Claude hands-on — one technical, one entrepreneurial. Then we put them in a room together and say: solve a real workforce problem. The techies build it. The entrepreneurs scope it, sell it, and serve the users. The workforce development authority gets measurable outcomes: skills gained, projects shipped, teams formed, problems solved.

This is not a bootcamp. It's an AI apprenticeship that produces working teams, not just certificates.

---

## Program Structure

### Phase 1: Separate Tracks (Weeks 1-4)

#### Track A: Builders (Techies / Developers)
**Who:** Software developers, IT pros, data analysts, cloud engineers — people who write code or want to.

**What they learn:**
- **Week 1: Claude Fundamentals**
  - Claude API basics — API keys, models (Haiku/Sonnet/Opus), system prompts
  - Anthropic SDK (Python & TypeScript)
  - Prompt engineering: system prompts, few-shot, chain-of-thought
  - Hands-on: Build a CLI tool that takes user input and returns Claude responses

- **Week 2: Claude Code & Agent SDK**
  - Claude Code as a development environment — how to build software with AI as pair programmer
  - Custom skills (.skill.md files), CLAUDE.md project context
  - Agent SDK: building autonomous agents that use tools
  - Hands-on: Build a custom Claude Code skill that automates a real workflow

- **Week 3: MCP & Tool Use**
  - Model Context Protocol — connecting Claude to external data sources
  - Tool use / function calling — giving Claude the ability to take actions
  - Building MCP servers (local file systems, databases, APIs)
  - Hands-on: Build an MCP server that connects Claude to a real data source (Google Sheets, CRM, local database)

- **Week 4: Ship Something Real**
  - Putting it all together: agent + tools + MCP + real users
  - Testing, error handling, deployment
  - 5-minute demo preparation (the Cohort Zero exit criteria)
  - Hands-on: Build and demo a working AI tool that solves a specific problem

**Exit criteria:** Working project in a Git repo + 5-minute live demo + ability to explain what they built and why.

---

#### Track B: Architects (Entrepreneurs / Solopreneurs / Community Curators)
**Who:** Small business owners, freelancers, community organizers, nonprofit leaders, career changers — people who solve problems for others but don't write code.

**What they learn:**
- **Week 1: AI Literacy & Claude as Thinking Partner**
  - What AI can and can't do — mental models, not hype
  - Claude as a thinking partner: brainstorming, drafting, analyzing, researching
  - Prompt design for business: customer research, market analysis, content creation
  - Hands-on: Use Claude to map a real problem in your business/community and generate 3 solution approaches

- **Week 2: AI Workflows for Your Work**
  - Building repeatable AI workflows: intake → process → output
  - Claude for operations: SOPs, email triage, meeting prep, proposal drafting
  - Claude for content: newsletters, social media, pitch decks, grant applications
  - Hands-on: Build a personal AI workflow that saves you 5+ hours/week

- **Week 3: Scoping AI Solutions for Real Problems**
  - How to interview stakeholders and identify problems worth solving
  - Writing problem briefs that a technical team can build from
  - User stories, acceptance criteria, success metrics — in plain language
  - What's buildable vs. what's not: understanding technical constraints without being technical
  - Hands-on: Identify a real workforce problem and write a problem brief with success criteria

- **Week 4: Pitching & Team Formation**
  - Presenting a problem + proposed solution to a mixed audience
  - How to evaluate technical talent and form working partnerships
  - Business model basics: who pays, who benefits, how it sustains
  - 5-minute pitch preparation
  - Hands-on: Deliver a 5-minute pitch for a real problem that needs a builder

**Exit criteria:** Problem brief with clear scope + 5-minute pitch + ability to articulate the problem, the user, and the value.

---

### Phase 2: The Merge (Weeks 5-8)

**What happens:** Both tracks come together. Architects pitch problems. Builders evaluate technical feasibility. Teams form around the best matches.

#### Week 5: Problem Fair + Team Formation
- Architects present their problem briefs (3 minutes each)
- Builders ask technical questions, evaluate buildability
- Facilitated team matching: each team gets 1-2 Architects + 2-3 Builders
- Teams pick their problem and commit

#### Week 6-7: Build Sprint
- Two-week sprint: teams build a working prototype
- Daily standups (15 min)
- Weekly check-ins with mentors
- Architects own the user relationship — testing with real users
- Builders own the technical execution — Claude API, MCP, Agent SDK
- Both learn from each other (the teach-to-learn loop in action)

#### Week 8: Demo Day
- Each team presents: the problem, the solution, the demo, the results
- Invited audience: workforce development officials, local businesses, potential sponsors
- Teams that want to continue get matched with ongoing support

---

### Phase 3: Teams in the Wild (Months 3-6, Optional/Supported)

Teams that emerge from Demo Day can continue building with:
- Monthly mentor check-ins
- Access to Alongside.ai community
- Introductions to local businesses and organizations with real problems
- Support for turning prototypes into sustainable micro-businesses or open-source tools

---

## Example Projects (AI Scribes and Beyond)

Real workforce problems that a Builder + Architect team could tackle:

| Problem | Architect Role | Builder Role | Who Benefits |
|---------|---------------|-------------|-------------|
| **AI Scribe for Social Services** | Interviews case workers, defines what needs capturing, tests with real users | Builds Claude-powered transcription + summary tool with MCP connection to case management system | Social workers drowning in paperwork |
| **Job Application Assistant** | Maps the job-seeker journey, defines success metrics, recruits testers | Builds Claude agent that tailors resumes, writes cover letters, preps for interviews from job posting | Job seekers at workforce centers |
| **Small Business AI Onboarding** | Identifies the 5 most common "I don't know where to start with AI" problems | Builds a guided Claude workflow with MCP tools that connects to the business's actual data | Local small businesses |
| **Community Resource Navigator** | Maps available resources (housing, food, childcare, training), defines user flows | Builds a conversational Claude agent that helps people find and apply for resources | Community members navigating services |
| **Meeting-to-Action Translator** | Works with nonprofit boards to define what "actionable meeting notes" means | Builds Claude tool that turns meeting recordings into structured action items with owners and deadlines | Nonprofit boards and committees |
| **Apprenticeship Matcher** | Interviews employers and apprentices, defines matching criteria | Builds Claude-powered matching system that pairs apprentices with mentors based on skills and interests | Workforce development programs |
| **Grant Writing Accelerator** | Identifies common grant application patterns, recruits nonprofit testers | Builds Claude workflow that drafts grant sections from organizational data + past successful applications | Small nonprofits competing for funding |
| **Training Content Localizer** | Identifies which training materials need adaptation, manages community review | Builds Claude pipeline that adapts workforce training content for different reading levels, languages, or industries | Training providers serving diverse populations |

---

## Why Workforce Development Authorities Should Care

### Measurable Outcomes
- **Skills gained:** Every participant exits with demonstrated AI competency (portfolio project + demo)
- **Teams formed:** Cross-disciplinary teams that match skills with real problems
- **Problems solved:** Working prototypes addressing actual workforce challenges
- **Jobs created/improved:** Builders gain marketable AI development skills; Architects gain AI integration skills for their existing work
- **Sustainability:** Teams can continue beyond the program as micro-businesses or community tools

### What Makes This Different
1. **Two tracks that need each other.** Most AI training is either "learn to code" or "learn to prompt." Neither produces outcomes alone. Builders without Architects build tools nobody uses. Architects without Builders have ideas they can't execute.

2. **Real problems, not homework.** The projects come from the community — workforce centers, local businesses, nonprofits. The work matters from day one.

3. **Teach-to-learn built in.** Builders teach Architects technical concepts. Architects teach Builders how to talk to users. Both get better at their own domain by explaining it to someone from the other.

4. **Claude specifically.** Not "generic AI tools." Claude's ecosystem (API, Agent SDK, MCP, Claude Code) is the most developer-friendly AI platform available. Participants leave with skills in the fastest-growing AI development ecosystem.

5. **Teams, not graduates.** The output is not 20 individuals with certificates. It's 5-7 working teams with prototypes, user feedback, and the ability to keep building.

---

## Program Economics

### Cost Structure (per cohort of 20 participants: 10 Builders + 10 Architects)
| Item | Cost | Notes |
|------|------|-------|
| Instructor / Facilitator | TBD | Dave Cobb + guest mentors |
| Claude API credits | ~$500-1,000 | Anthropic may offer education credits |
| Venue / virtual platform | TBD | Workforce center space, hybrid option |
| Materials & curriculum | Minimal | Open-source, built on Alongside pipeline |
| Program coordination | TBD | Scheduling, communications, mentor matching |

### Revenue / Funding Sources
- **Workforce development grants** (WIOA, state workforce boards, DOL)
- **Corporate sponsors** (local businesses who get their problems solved)
- **Anthropic education program** (potential API credit sponsorship)
- **Participant contribution** (sliding scale, pay-what-you-can after employment)
- **Downstream revenue** from teams that become businesses

### The Flywheel
```
Workforce Authority funds the cohort
    → Participants learn Claude skills
        → Teams form around real problems
            → Problems get solved for local businesses/orgs
                → Businesses sponsor next cohort
                    → Workforce Authority sees outcomes, funds again
```

---

## Alongside Differentiators

This is not a program that happens to use the Alongside name. It IS the Alongside model:

- **Learn by teaching.** Builders teach Architects technical concepts. Architects teach Builders user research and problem scoping. The teach-to-learn loop is the pedagogy.
- **Beside, not above.** No lecturing. Facilitators hold space. Participants learn from each other.
- **Days ahead, not decades ahead.** Graduates of Cohort 1 become mentors for Cohort 2. The community grows by recursion.
- **Ship, don't study.** Every phase ends with something real: a tool, a demo, a pitch, a team. Learning is measured by output, not hours logged.
- **Debug the human too.** The soft curriculum — overcoming imposter syndrome, presenting your work, collaborating across skill gaps, handling ambiguity — is as important as the technical curriculum.

---

## Next Steps

1. **Validate with a workforce development authority** — Identify 1-2 local/regional workforce boards and pitch the concept
2. **Secure Claude API education credits** — Reach out to Anthropic's education/community programs
3. **Recruit Cohort Zero** — 5 Builders + 5 Architects for a pilot run
4. **Identify 3-5 real problems** — Partner with local orgs who have workforce problems worth solving
5. **Build the curriculum** — Leverage existing Alongside skills + Claude documentation
6. **Run the pilot** — 8 weeks, document everything, measure outcomes
7. **Package for replication** — Open-source the curriculum so other communities can run it (I win by people copying me)

---

## The One-Liner

**"We teach techies and entrepreneurs to build AI solutions with Claude, then we put them together to solve real workforce problems. The output is working teams, not just certificates."**

---

*This program design is built on the Alongside.ai philosophy: learn by teaching, build alongside each other, ship real things that help real people. The Claude ecosystem provides the technical platform. Workforce development funding provides the economic engine. The community provides everything else.*
