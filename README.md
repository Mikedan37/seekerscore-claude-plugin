# Seeker for Claude

Match your résumé to live job postings and check it against a specific job description, inside Claude Code,
the Claude apps and Cowork. Powered by Seeker.

## How to use it

- **Match command:** run `/seekerscore:match` with the path to your résumé file, or with nothing to paste the
  résumé text. You get the top 5 live jobs for your résumé, with links.
- **Check command:** run `/seekerscore:check` with your résumé file and a job description file. You get the skill
  overlap and what is missing for that one job.

You can also just ask ("which open jobs fit my résumé in resume.md?") and the plugin's skills call Seeker for you.

## What it does

| Tool | What you get |
|---|---|
| `match_resume` | The 5 live postings that best fit your résumé, from Seeker's 350,000+ jobs: title, company, location, fit label, reason, link. Takes up to a minute; the first match for a new résumé can need a second call, which the plugin makes once. |
| `check_resume_against_job` | Skill overlap with one job description, matched skills, missing required and preferred skills, experience-level fit. |

Both tools are **read-only**. Seeker never applies to jobs from here and needs no account.
Fit labels and overlap describe how well a résumé matches a posting; they are not interview or hiring odds.

## Privacy

Your résumé text (and the job description, for the check) is sent to Seeker only when you ask, to compute the
result. It is handled the same way as a résumé uploaded on the Seeker website, as described in Seeker's privacy
policy, which is linked from this plugin's directory listing. Leave out your phone number and home address; they
are not needed.

## Limits

A few matches per person every 10 minutes and a daily cap, so the service stays fast for everyone.

## Support

Use the support link on this plugin's directory listing.
