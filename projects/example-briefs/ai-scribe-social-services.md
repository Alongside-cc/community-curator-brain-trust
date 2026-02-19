# Problem Brief: AI Scribe for Social Services

## The Problem
Social workers spend 30–40% of their time on documentation — writing case notes, intake forms, progress reports, and referral letters. This time comes at the expense of direct client service. Burnout and staff turnover in social services is closely linked to administrative burden.

## Current State
Workers type notes manually after each client interaction, often from memory hours later. Notes are inconsistent in quality and format. Supervisors spend time reviewing and requesting revisions. Important details get lost.

## Proposed Solution
An AI scribe that listens to (or reads) a voice memo or rough notes from a worker and produces a formatted, professional case note in the agency's required format. The worker reviews and approves — they never start from a blank page.

**User flow:**
1. Worker speaks a 2-minute voice memo after a client visit
2. Tool transcribes and structures it into a case note
3. Worker reviews, edits in 30 seconds, approves
4. Note is ready for the case management system

## Who Benefits
- **Primary:** Social workers (less burnout, more time with clients)
- **Secondary:** Clients (workers are more present and less rushed)
- **Tertiary:** Agency supervisors (consistent, higher-quality documentation)

## Success Metrics
- Average time to complete a case note drops from 15 min to 3 min
- Worker satisfaction with documentation process improves (pre/post survey)
- Note quality scores (supervisor review) stay the same or improve

## Technical Constraints
- Must handle PHI — strict privacy requirements (HIPAA)
- Audio transcription needed (Whisper API or similar)
- Output format must match agency's case management template
- No data should be stored after note is generated

## MVP Scope
Text-only version first: worker pastes rough notes, gets back a formatted case note. No audio in MVP. No integration with case management system.

## About the Author
*[Your name, your connection to social services or workforce development]*
