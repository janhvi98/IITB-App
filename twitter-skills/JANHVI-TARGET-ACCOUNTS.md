# Janhvi — Target Twitter Accounts
# @nandwani_janhvi | Updated manually or via Claude when new accounts are discovered

> This file is the source of truth for who to follow and who to keep.
> Review monthly. Remove anyone who has gone inactive, pivoted to brand content, or stopped posting real takes.

---

## HOW TO USE THIS FILE

- Add accounts here when you find someone worth following
- Note WHY they're worth following — makes the monthly cleanup faster
- Tag each with a category and a status
- Monthly: run a pass through this list, check who's still active and relevant, unfollow the rest

**Status tags:**
- `FOLLOW` — follow immediately
- `FOLLOWING` — already following
- `WATCH` — not following yet, check back in 2 weeks
- `REMOVE` — unfollow, no longer relevant or active

---

## CATEGORY 1 — Voice AI Engineers & Builders

People actually building voice AI products, not writing about them from the outside.

| Handle | Name | Why | Status |
|--------|------|-----|--------|
| (add here) | | | FOLLOW |

**Search to refresh this list monthly:**
```
"Vapi" filter:replies lang:en min_faves:3
"Bland AI" lang:en filter:replies
"Retell" "voice" lang:en min_faves:5
"ElevenLabs" filter:replies lang:en
"voice agent" "production" lang:en
```

---

## CATEGORY 2 — AI Infra / Evals / LLM Testing

People building or thinking seriously about AI reliability, testing, evals, CI/CD for agents.

| Handle | Name | Why | Status |
|--------|------|-----|--------|
| (add here) | | | FOLLOW |

**Search to refresh this list monthly:**
```
"LLM eval" lang:en min_faves:10
"AI agent" "reliability" lang:en
"agent testing" lang:en
"AI QA" lang:en
"evals" "production" lang:en
```

---

## CATEGORY 3 — YC Founders (S24 / W25 / S25)

AI-focused YC founders who post real building updates, not just PR.

| Handle | Name | Company | Batch | Status |
|--------|------|---------|-------|--------|
| (add here) | | | | FOLLOW |

**How to find:** ycombinator.com/companies filtered to AI batches, then find founders on X manually.

---

## CATEGORY 4 — IIT Alumni (Active on X)

IITB/IITD/IITM people in SF, Bangalore, or building in AI. Active posters, not LinkedIn cross-posters.

| Handle | Name | IIT | Where now | Status |
|--------|------|-----|-----------|--------|
| (add here) | | | | FOLLOW |

---

## CATEGORY 5 — India AI Builders

Bangalore/Mumbai/Delhi engineers and founders building in AI with real opinions.

| Handle | Name | What they build | Status |
|--------|------|----------------|--------|
| (add here) | | | FOLLOW |

**Search to refresh monthly:**
```
"AI" "Bangalore" lang:en min_faves:5
"building" "India" "AI" lang:en
"IIT" "startup" lang:en min_faves:10
```

---

## CATEGORY 6 — People Who've Engaged With Janhvi

Anyone who replied to or retweeted one of Janhvi's posts and matches the green flags below.

| Handle | Name | Which post they engaged with | Status |
|--------|------|------------------------------|--------|
| (add here) | | | FOLLOW |

---

## GREEN FLAGS (worth following)

- Posts about specific failures or mistakes
- Replies to others with real technical opinions
- Shares actual numbers or data
- Has been posting consistently for 6+ months
- Gets substantive replies from other technical people
- Under 5,000 follows, over 500 followers

## RED FLAGS (skip)

- Display name has 3+ emojis
- Posts are 80%+ retweets with no added comment
- Bio lists 4+ roles (founder / CEO / investor / advisor / speaker)
- Posts are product announcements only — no opinions
- Under 50 tweets total
- Follows 5,000+, followed by 300

---

## MONTHLY CLEANUP — Run First of Every Month

**Step 1 — Check this file:**
- Go through every FOLLOWING entry
- Visit their profile: still posting? Still relevant? Still a real person and not brand content?
- Mark inactive or irrelevant ones as REMOVE

**Step 2 — Unfollow:**
- Use X's following list or a tool like Typefully to action the REMOVE list
- Target: remove at least as many as you add that month (keep ratio healthy)
- Hard limit: no more than 30 unfollows/day

**Step 3 — Refresh each category's search:**
- Run the searches listed in each category above
- Add 10–15 new candidates per category to the WATCH list
- Follow the best ones immediately, watch the rest

**Step 4 — Update this file:**
- Move statuses: FOLLOW → FOLLOWING after following, WATCH → FOLLOW or remove after 2 weeks
- Note the date of the cleanup at the top of the file

**Last cleanup:** (update this date each month)

---

## AUTOMATION NOTE

When xmcp (X API) is connected, Claude can:
1. Run the searches above automatically
2. Pull follower/following counts and recent post frequency for each candidate
3. Surface a shortlist matching the green flags
4. Queue them here as WATCH entries for you to approve

You approve, Claude follows. No bulk auto-following ever.
