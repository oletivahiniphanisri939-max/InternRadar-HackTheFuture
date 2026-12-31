# InternRadar
Open dist/index.html in Chrome or Edge. No build, login or keys needed. For static hosting serve dist as the root.

## Demo
1. Select Data Analyst Intern. The fictional applicant covers three of three skills and meets the year requirement.
2. Edit profile and replace the résumé with SQL. Coverage drops to 33%. Change the graduation year to 2028 to pause the draft.
3. Restore 2027. Save a role, enter an answer, reload and filter by Drafts. Export the answer as text.
4. Report a concern to pause the application. Clear your flag to restore it.
5. Check a posting accepts real text and comma-separated skills. Try "registration fee" to trigger review. Manual entries are unverified.
6. Scan live board queries the public Cloudflare Greenhouse endpoint. Connectivity, CORS and board availability may limit results. An unavailable response leaves status unknown.

## Implementation
HTML, CSS and JavaScript with localStorage. Only live scans request external data. Live links must use HTTPS, an allowed hostname and include the posting ID. Keyword matching uses normalized words and phrases. Skill coverage is matched terms divided by listed terms. Results cannot establish employer legitimacy. Live listings require a fresh scan after reload. Drafts persist by posting ID. Clear local data before leaving a shared computer.

