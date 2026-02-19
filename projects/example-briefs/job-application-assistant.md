# Problem Brief: Job Application Assistant

## The Problem
Job seekers — especially those re-entering the workforce, changing industries, or lacking college degrees — struggle to translate their real-world experience into language that gets them past automated screening. A single job application can take 2–4 hours. Most never hear back.

## Current State
Applicants write generic cover letters, copy-paste the same resume to every job, and guess at keywords. ATS (applicant tracking systems) filter them out before a human ever sees their application. Career coaches are expensive and hard to access.

## Proposed Solution
An AI assistant that helps job seekers customize their application for a specific job posting. The user pastes their resume and the job description; the tool highlights gaps, suggests how to reframe experience, and drafts a tailored cover letter.

**User flow:**
1. User pastes their resume
2. User pastes a job posting they want to apply for
3. Tool identifies matched skills, gaps, and keywords
4. Tool generates a tailored cover letter
5. User edits and sends

## Who Benefits
- **Primary:** Job seekers, especially non-traditional candidates
- **Secondary:** Workforce development programs (better placement rates)
- **Tertiary:** Employers (better-matched applicants reach them)

## Success Metrics
- Interview rate for users who apply with the tool vs. without
- Time to complete an application (target: under 30 minutes)
- User confidence rating before/after using the tool

## Technical Constraints
- Resume parsing (PDF/Word) needed for non-technical users
- No job board API integration needed for MVP
- Output should be editable, not just displayed

## MVP Scope
Text-only: user pastes resume text and job description text. Tool returns: match analysis + cover letter draft. No file uploads, no job board integration.

## About the Author
*[Your name, your connection to workforce development or job seeking]*
