# Execution Steps — Janhvi Nandwani Twitter (@janhiri)

> Founding member at Cekura | IIT Bombay → SF | AI QA for voice agents

---

# PHASE 0: SETUP (Day 1–2)

## Step 1 — Profile

Do this before the first tweet.

- [ ] **Username:** @janhiri (confirm it's set)
- [ ] **Display name:** Janhvi Nandwani
- [ ] **Bio (paste this exactly):**
  ```
  Founding member @Cekura | we test AI agents before they fail in prod
  IIT Bombay → San Francisco
  Building in public 🧵
  ```
- [ ] **Profile photo:** Clear headshot — well-lit, friendly, real (not a logo)
- [ ] **Header image:** Something personal — SF skyline, desk setup, team moment, whiteboard
- [ ] **Website:** cekura.ai (or personal site if she has one)
- [ ] **Pin tweet:** Write the intro thread first (Step 4), pin it the moment it's posted

---

## Step 2 — Tools (30 minutes)

**Scheduling — set up Typefully:**
```bash
cat /home/user/workspace/twitter-skills/05-scheduling/typefully--SKILL.md
```
- [ ] Connect @janhiri to Typefully
- [ ] Create a workspace: "Janhvi — Content Calendar"
- [ ] Set up 6 recurring slots per week (Mon–Sat, per schedule in plan)

**Shadowban monitor — install before posting anything:**
```bash
cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md
```
- [ ] Install shadowban-scanner extension (Chrome/Firefox)
- [ ] Set a Friday calendar reminder: "run shadowban check"

**Content drafting tools:**
```bash
# For thread writing
cat /home/user/workspace/twitter-skills/02-thread-creation/tweet-writer-sprut--SKILL.md
cat /home/user/workspace/twitter-skills/02-thread-creation/threadwriter--SKILL.md

# For replies
cat /home/user/workspace/twitter-skills/02-thread-creation/reply-maker--SKILL.md
```

---

## Step 3 — Safety Limits (Non-negotiable)

| Action | Week 1–2 | Week 3–4 | Month 2 | Month 3+ |
|--------|----------|----------|---------|----------|
| Posts/day | 1 | 1 | 1–2 | 2–3 |
| Follows/day | 20 | 30–35 | 50 | 75 |
| Unfollows/day | 0 | 10 | 20 | 30 |
| Likes/day | 20 | 35 | 50 | 75 |
| Replies/day | 10 | 20 | 35 | 50 |
| Delay (if automated) | 40–60s random | 35–50s | 25–45s | 15–30s |
| Duplicate content | NEVER | NEVER | NEVER | NEVER |

Never follow more than you unfollow over time. X watches the follow/follower ratio and flags accounts that follow aggressively without reciprocation. Personal accounts get flagged faster than brand accounts. Keep it human.

---

## Step 4 — Write the Backlog Before Going Live

14 posts. Write all of them before the first one goes out. Use Typefully drafts.

```bash
# Use this skill to draft:
cat /home/user/workspace/twitter-skills/02-thread-creation/tweet-writer-sprut--SKILL.md
cat /home/user/workspace/twitter-skills/02-thread-creation/threadwriter--SKILL.md
```

| # | Format | Topic | Pillar |
|---|--------|-------|--------|
| 1 | Intro thread (6–8 tweets) | Who I am — IITB → Cekura → SF. Why I'm tweeting now. | Journey |
| 2 | Monday thread | Build in public: Week 1 at Cekura update | Build in Public |
| 3 | Single tweet | Hot take: "most AI agent failures are testing failures, not model failures" | Hot Take |
| 4 | Thread (5 tweets) | Why evaluating voice AI is 10× harder than evaluating a text LLM | Technical |
| 5 | Story tweet | One specific IITB moment that changed how I think about building | Journey |
| 6 | Monday thread | Build in public: Week 2 update with one real metric | Build in Public |
| 7 | Thread (6 tweets) | 5 voice AI failure modes we see in production that no one talks about | Technical |
| 8 | Story tweet | What moving from IITB to SF actually felt like — the real version | Journey |
| 9 | Single tweet | Women in AI: one specific experience, one concrete takeaway | Perspective |
| 10 | Monday thread | Build in public: Week 3 — one thing we got wrong and fixed | Build in Public |
| 11 | Thread (5 tweets) | What 75+ voice AI deployments taught me about where agents fail | Technical |
| 12 | Story tweet | The customer conversation that changed how I think about our product | Build in Public |
| 13 | Hot take | Voice AI market take — where it's heading, backed by what we've seen | Hot Take |
| 14 | Thread | What I'd tell myself before joining a YC startup from IITB | Journey |

---

# PHASE 1: LAUNCH (Day 3–7)

## Step 5 — Day 3: Go Live

**Morning:**
- [ ] Post the intro thread (#1 from backlog)
- [ ] Follow 20 targeted accounts (list below)
- [ ] Pin the intro thread immediately after posting

**Target accounts to follow on Day 1:**
```
Voice AI builders: Vapi founders, Bland AI team, Retell AI, ElevenLabs engineers
YC network: S24/W25 founders, YC partners who post about AI
AI engineers: people tweeting about LLM evals, agent reliability, AI infra
IIT alumni: IITB people in SF/NY/Bangalore building in tech
India tech: Indian founders building in AI, Bangalore startup scene
```

See Step 6A for full following schedule, search queries, and red flags.

**Afternoon (30 min):**
- [ ] Find 5 posts from the target accounts above
- [ ] Write and post 5 substantive replies — add something specific from Cekura's experience

---

## Step 6 — Day 4–7: Build the Habit

Each day (takes ~45 min total):

**Morning (20 min):**
- Post one piece of content from the backlog (use Typefully schedule)
- Follow 15–20 new relevant accounts (see Step 6A)

**Afternoon (25 min):**
- Reply to 5–8 posts from target accounts
- Like 3–5 posts from IIT alumni / YC founders

**Do NOT:**
- Post more than once a day this week
- Use any automation this week — 100% manual

---

## Step 6A — Developer Follow Schedule (Ongoing)

### Who to follow — real people only

Target: individual engineers and builders, not company accounts. Not product launches. Not reposts with no added comment.

**Categories (in priority order):**

1. **Voice AI engineers** — people actually building with Vapi, Bland AI, Retell, ElevenLabs. Find them in the replies, not the original posts.
2. **AI infra / evals engineers** — people posting about LLM testing, agent reliability, CI/CD for AI, evaluation frameworks
3. **YC S24/W25 founders** — building AI products, active posters
4. **IIT alumni in SF/Bangalore** — active on X, not just LinkedIn cross-posters
5. **India AI builders** — Bangalore/Mumbai/Delhi engineers in AI who have real opinions

**Search queries to run (X search, People filter):**

```
"voice agent" lang:en -filter:links min_faves:5
"Vapi" filter:replies lang:en
"LLM eval" lang:en min_faves:10
"AI agent" "production" lang:en
"voice AI" "failure" lang:en
"AI QA" lang:en
"agent reliability" lang:en
"IIT Bombay" "AI" lang:en
```

Run these in X search, switch to "People" or "Latest" tab, and look at who's replying — that's where the real builders are.

**Red flags — skip immediately:**
- Display name has 3+ emojis (🚀🔥💡 types)
- Posts are 80%+ retweets
- Bio lists 4+ roles (founder / CEO / investor / advisor / speaker)
- Posts are product announcements with no personal opinion
- Under 50 tweets total
- Follows 5,000+ but only followed by 300

**Green flags — good follow:**
- Posts about specific failures or mistakes
- Replies to others with real opinions
- Shares data or numbers (not vibes)
- Has been posting consistently for 6+ months
- Gets replies from other technical people

### Session schedule — Week 1–2 (20 follows/day, 3 sessions)

| Time (IST) | Follows | Category focus |
|-----------|---------|----------------|
| 9am | 7 | Voice AI engineers (Vapi / Bland / Retell ecosystem) |
| 1pm | 7 | AI infra / evals / LLM testing people |
| 6pm | 6 | IIT alumni + India AI builders |

### Session schedule — Week 3–4 (30–35 follows/day, 3 sessions)

| Time (IST) | Follows | Category focus |
|-----------|---------|----------------|
| 8am | 10–12 | Voice AI engineers |
| 2pm | 10–12 | AI infra / YC founders |
| 8pm | 10–11 | IIT alumni / India AI |

### Session schedule — Month 2 (50 follows/day, 3 sessions)

Same structure. Add a new search: find the people who've been replying to Janhvi's own posts and follow them back if they match the green flags above.

### Session schedule — Month 3+ (75 follows/day)

Add: follow people who engage with the viral threads (Step 11). Anyone who retweets or replies to Janhvi's best posts is a warm lead — follow them.

### Daily engagement block (separate from following)

See Step 8 for the full reply ramp (10/day → 50/day). The engagement block below runs alongside the reply sessions.

| Time | Action |
|------|--------|
| 9am | Like 3–5 posts from your feed while doing the morning reply session |
| 6pm | Reply to anyone who replied to your own posts — always, same day |

Reply into conversations, not just at individual posts. The algorithm weights participation in active threads significantly higher than replies to static posts.

### What good content looks like (for liking / replying)

**Engage with:**
- Someone sharing a real failure or mistake
- A technical thread with actual numbers or data
- A hot take that's controversial but grounded
- A reply chain where smart people are disagreeing productively

**Skip:**
- Company announcement posts ("We're thrilled to announce...")
- Product launch threads (press release tone)
- Generic advice threads ("10 things I learned building a startup")
- Retweets with no added comment
- Anything that reads like it was written by ChatGPT

### When xmcp is live

Once the X API is connected, this follow research can be automated — Claude runs the searches, surfaces a shortlist of candidates matching the green flags, and queues them for you to approve before any follow happens. Keeps the pace human, cuts your manual search time to near zero.

---

# PHASE 2: RHYTHM (Week 2–4)

## Step 7 — Activate the Weekly Calendar

Load into Typefully and schedule:

```
Monday    8am IST  — Build in public thread (write Sunday night)
Tuesday   10am IST — Technical thread
Wednesday 9am IST  — IIT → SF story tweet
Thursday  2pm IST  — Hot take / reaction
Friday    10am IST — Build in public recap or customer story
Saturday  12pm IST — Women in AI / perspective (only if she has something real)
```

**The Monday thread is the most important post of the week.**
Write it Sunday. Sleep on it. Post Monday morning. Reply to every comment for the first hour.

---

## Step 8 — The Reply Habit (Daily)

Replies are the highest-leverage activity on X. They get you in front of audiences you don't have yet. The ramp below is deliberate — start slow so the account doesn't get flagged, build to 50/day by month 3.

### Reply ramp schedule

| Phase | Replies/day | Sessions | Time/day |
|-------|------------|----------|----------|
| Week 1–2 | 10 | 2 sessions of 5 | ~20 min |
| Week 3–4 | 20 | 2 sessions of 10 | ~35 min |
| Month 2 | 35 | 3 sessions | ~45 min |
| Month 3+ | 50 | 3 sessions | ~60 min |

### Session structure

**Week 1–2 (2 sessions):**
```
9am  — 5 replies to voice AI / AI infra conversations
6pm  — 5 replies to own post engagement + IIT/India accounts
```

**Week 3–4 (2 sessions):**
```
9am  — 10 replies (voice AI, evals, YC accounts)
6pm  — 10 replies (own engagement, IIT alumni, India builders)
```

**Month 2+ (3 sessions):**
```
9am  — 12–15 replies (voice AI / AI infra conversations)
1pm  — 10–12 replies (YC founders, trending AI topics)
6pm  — 10–12 replies (own engagement + IIT/India)
```

### Where to find conversations to reply to

```
"voice AI" lang:en min_faves:5 (Latest tab)
"AI agent" "production" lang:en
"LLM eval" lang:en
"Vapi" filter:replies
"voice agent" "failure" lang:en
```

Look at the reply chains, not just original posts. The best spots to add value are threads where a conversation is already happening.

### Reply quality checklist

Before posting, does it:
- [ ] Add something the original post didn't say?
- [ ] Use a specific data point or example from Cekura's experience?
- [ ] Sound like a human wrote it?
- [ ] Avoid being a pitch for Cekura?

If yes to all 4 — post it.

Use this skill for help writing replies:
```bash
cat /home/user/workspace/twitter-skills/02-thread-creation/reply-maker--SKILL.md
```

---

## Step 8A — Monthly Follow Cleanup (First of Every Month, 20 min)

The follow list needs to stay clean. Inactive people, brand accounts that slipped through, and people who pivoted to posting product launches — remove them.

**Reference file:** `JANHVI-TARGET-ACCOUNTS.md` — this is the source of truth for who to follow and who to keep.

**Process:**
1. Open `JANHVI-TARGET-ACCOUNTS.md` — go through every FOLLOWING entry
2. Visit each profile: still posting real content? Still a person, not a brand? Mark dead accounts and brand-pivots as REMOVE
3. Unfollow the REMOVE list — max 30/day, spread across 2 days if needed
4. Run the refresh searches listed in each category of the accounts file
5. Add 10–15 new WATCH candidates per category
6. Follow the best immediately, watch the rest for 2 weeks
7. Update the "Last cleanup" date in `JANHVI-TARGET-ACCOUNTS.md`

**Goal:** Remove at least as many as you add each month. Keep the follow/follower ratio healthy.

When xmcp is live: Claude can run the searches automatically, pull post frequency data for each candidate, and surface a shortlist for approval. You approve, Claude follows. No bulk auto-following.

---

## Step 9 — Weekly Check (Every Friday, 10 min)

- [ ] Run shadowban check on @janhiri
- [ ] Check follower count vs last week
- [ ] Note which post got the most impressions
- [ ] Adjust next week: do more of what worked
- [ ] Confirm next week's backlog is ready in Typefully

```bash
cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md
cat /home/user/workspace/twitter-skills/04-analytics-community/x-daily-analytics.md
```

---

# PHASE 3: GROWTH (Month 2+)

## Step 10 — The 12-Week Build-in-Public Streak

Starting Week 1: post a Monday build-in-public thread every single week for 12 consecutive weeks.

Do not skip. Not even one week.

This single habit has taken founders from 0 → 5,000+ followers. The compounding effect starts around week 6–8 when people start sharing the threads because they've seen the pattern.

Use:
```bash
cat /home/user/workspace/twitter-skills/02-thread-creation/threadwriter--SKILL.md
```

---

## Step 11 — First Viral Thread (Aim for Month 2)

The fastest path to 1,000 followers is one thread with data nobody else has.

Janhvi has it: real failure mode data from 75+ voice AI deployments.

**Thread concept:**
```
We've tested 75+ AI voice agents in production.

Here's what actually breaks them — ranked by how often we see it:

[Real data. Real failure modes. Specific. Not vague.]
```

Use:
```bash
cat /home/user/workspace/twitter-skills/01-posting-automation/twitter-algorithm-optimizer--SKILL.md
```

Post on a Tuesday at 10am IST. Reply to every comment in the first 2 hours.
Engagement in the first hour is the biggest signal the algorithm uses.

---

## Step 12 — IIT Bombay Network Activation (Month 2)

- [ ] Follow every IITB alumni she knows who is active on Twitter
- [ ] DM 5–10 IITB people she knows personally — tell them she's building in public, ask them to share when something resonates
- [ ] Post one thread specifically calling out the IITB angle: "Building from IITB to YC" — this gets heavy traction in the India tech Twitter community
- [ ] Tag WnCC / InstiApp in one relevant post

---

## Step 13 — India Office Content (When It Opens)

This is a major content moment. Plan ahead:

- [ ] Tweet the day it's announced — personal, emotional, specific
- [ ] Thread: "Why we're building Cekura in India — from someone who left IITB for SF"
- [ ] Hiring posts for India roles — frame as a personal invitation from Janhvi
- [ ] Photos from India office — real, human, not PR

---

## Step 14 — Twitter Space (Month 3)

Host or co-host one Twitter Space.

**Best topic for Janhvi:** "What it's actually like to build AI testing infrastructure — the stuff nobody writes about"

**Format:** 45 min. 2–3 co-hosts from her network (other founders, AI engineers she's been replying to).

**Promote:** 3 posts across 3 days leading up to it.

**After:** Post a summary thread with 5 key takeaways — that thread will outlast the Space.

---

# METRICS

| Metric | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| Followers | 300–500 | 2,000–3,000 | 6,000–10,000 |
| Avg impressions/thread | 2,000 | 15,000 | 50,000 |
| Profile visits/week | 300 | 3,000 | 10,000 |
| DMs / inbound interest | 2–3/mo | 15–20/mo | 50+/mo |

The @janhiri account will grow faster than a brand account because personal accounts get more algorithmic distribution and people follow people, not logos.

---

# EMERGENCY: IF ACCOUNT GETS FLAGGED

1. Stop everything for 48 hours
2. Check: `cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md`
3. Do NOT create a new account
4. Resume manually — 1 post/day for 1 week
5. File Twitter Help Center appeal if suspended

---

# FULL SKILLS REFERENCE

| Task | Skill |
|------|-------|
| Draft tweets & threads | `02-thread-creation/tweet-writer-sprut--SKILL.md` |
| Structure a thread | `02-thread-creation/threadwriter--SKILL.md` |
| Write replies | `02-thread-creation/reply-maker--SKILL.md` |
| Blog/notes → thread | `02-thread-creation/tweet-thread-from-blog--SKILL.md` |
| Algorithm optimization | `01-posting-automation/twitter-algorithm-optimizer--SKILL.md` |
| Schedule posts | `05-scheduling/typefully--SKILL.md` |
| Shadowban check | `07-safety-protection/shadowban-scanner--README.md` |
| Pull analytics | `04-analytics-community/x-daily-analytics.md` |
| Monitor keywords/convos | `03-research-scraping/x-skill-composio--SKILL.md` |
| Scrape profiles / discovery | `03-research-scraping/x-twitter-scraper-davepoon--SKILL.md` |
| X search + profile research | `03-research-scraping/x-research-skill-rohun--SKILL.md` |
| Post directly via API | `xmcp/server.py` (needs .env with API keys) |
| Target accounts + monthly cleanup | `twitter-skills/JANHVI-TARGET-ACCOUNTS.md` |
