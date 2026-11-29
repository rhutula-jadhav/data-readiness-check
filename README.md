# Data Readiness Check

*Check your data before you automate it or put AI on top of it.*

## The problem

Automation doesn't fix messy data. It scales it. If product names, codes or files are inconsistent, an automation or AI agent repeats the mistake hundreds of times, faster than anyone can catch it.

## Why I built this

I work on product and creative data for a global consumer brand. More than once, a "just automate it" request turned out to be a data problem first:

- A launch platform showed wrong or missing product data. I traced the defects across several connected systems, got most fixed at the source, and escalated the rest to the right decision-makers.
- A large batch of products was flagged as "broken by the API." It was actually two different problems (data missing at the source vs. data not syncing), each with a different owner.
- Before automating image uploads, I checked the files and found a significant share didn't follow the naming rule. Automating them would have scaled the errors, so the team agreed to fix record creation first.

## The checklist (before anything gets automated)

1. **Source of truth:** for every field, which system is the real owner?
2. **Naming rules:** is there one agreed format, and does the data actually follow it?
3. **Sync check:** compare the same records across systems. Is it missing at the source or not flowing through?
4. **Ownership:** who fixes bad data when it's found?
5. **Small test first:** run a small batch and check every result. Don't trust the tool's own "done" message.
6. **Validation gate:** nothing goes live until it passes the check.

## How to use it

Copy the checklist and run through it with the team that owns the data, before anyone builds the automation. If you can't answer a question, that's your first fix.
