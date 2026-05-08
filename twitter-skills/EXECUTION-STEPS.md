# Execution Steps — Cekura & Janhvi Twitter Setup

> Cekura: YC-backed AI QA for voice & chat agents | @Cekura
> Janhvi Nandwani: Founding member | @janhiri

---

# OUTPUT 2: STEP-BY-STEP EXECUTION PLAN

---

## PHASE 0: SETUP (Day 1–3)

### Step 1 — Profile Optimization

**@Cekura account:**
- [ ] **Username:** @Cekura or @CekuraAI
- [ ] **Name:** Cekura
- [ ] **Bio:**
  ```
  Automated QA for voice & chat AI agents 🎙️
  Simulate thousands of edge cases before production
  75+ teams | YC-backed
  cekura.ai
  ```
- [ ] **Profile photo:** Cekura logo — clean, square, high contrast (400×400px)
- [ ] **Header image:** Product UI screenshot or tagline visual (1500×500px)
- [ ] **Website:** cekura.ai
- [ ] **Location:** San Francisco, CA
- [ ] **Pin tweet:** Best product demo or "what is Cekura" thread

**@janhiri account:**
- [ ] **Name:** Janhvi Nandwani
- [ ] **Bio:**
  ```
  Founding member @Cekura | AI QA for voice agents 🎙️
  IIT Bombay → San Francisco
  Building in public 🧵
  ```
- [ ] **Profile photo:** Professional headshot — clear, friendly, well-lit
- [ ] **Header:** Team/SF office/whiteboard — something real
- [ ] **Website:** cekura.ai or personal site
- [ ] **Pin tweet:** Introductory "who I am + what I'm building" thread

---

### Step 2 — Tools Setup

**Scheduling (do this day 1):**
```bash
# Read Typefully skill for setup instructions
cat /home/user/workspace/twitter-skills/05-scheduling/typefully--SKILL.md
cat /home/user/workspace/twitter-skills/05-scheduling/typefully-cli--SKILL.md
```
- [ ] Connect @Cekura to Typefully
- [ ] Connect @janhiri to Typefully
- [ ] Create content calendar workspace in Typefully

**Shadowban monitoring (set up before any automation):**
```bash
cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md
```
- [ ] Install shadowban-scanner browser extension on Chrome/Firefox
- [ ] Bookmark: run manual check every Friday

**Composio X API connection (for automation — Week 3+):**
```bash
cat /home/user/workspace/twitter-skills/06-api-developer/x-api-affaan--SKILL.md
cat /home/user/workspace/twitter-skills/06-api-developer/x-api-langalpha--SKILL.md
```

**Content generation skills:**
```bash
# For drafting tweets
cat /home/user/workspace/twitter-skills/02-thread-creation/tweet-writer-sprut--SKILL.md

# For converting Cekura blog posts → threads
cat /home/user/workspace/twitter-skills/02-thread-creation/tweet-thread-from-blog--SKILL.md

# For writing reply content
cat /home/user/workspace/twitter-skills/02-thread-creation/reply-maker--SKILL.md
```

---

### Step 3 — Safety Limits (Set Before Anything Else)

These limits apply to ALL automation. Hard limits — do not exceed.

| Action | Week 1–2 (Warm-up) | Month 2 | Month 3+ Max |
|--------|-------------------|---------|-------------|
| Tweets/day | 5 | 15 | 50 |
| Follows/day | 20 | 100 | 400 |
| Likes/day | 20 | 50 | 100 |
| Replies/day | 10 (manual) | 20 | 30 |
| Delay between actions | 30–60s random | 20–40s random | 15–30s random |
| Duplicate tweets | NEVER | NEVER | NEVER |

```python
# Required delay pattern for any automation script
import random, time
time.sleep(random.uniform(20, 45))  # between every automated action
```

---

### Step 4 — Content Backlog (Create Before Going Live)

Write 14 posts for each account before the first tweet goes out.

**@Cekura — 14-post backlog:**
```
Use: 01-posting-automation/twitter-algorithm-optimizer--SKILL.md
     02-thread-creation/threadwriter--SKILL.md
```

| # | Type | Topic |
|---|------|-------|
| 1 | Intro tweet | What is Cekura in 1 sentence + link |
| 2 | Problem thread | Why AI voice agents fail in production |
| 3 | Product demo | GIF/video of Cekura generating 1000 test cases |
| 4 | Industry stat | Voice AI market size + reliability problem |
| 5 | Hot take | "You don't have an AI problem, you have a QA problem" |
| 6 | Customer win | Healthcare AI agent case study (anonymized) |
| 7 | Education thread | 5 metrics every voice AI team should track |
| 8 | Product feature | Accent/persona diversity in test generation |
| 9 | Social proof | Customer quote + outcome |
| 10 | Hot take #2 | CI/CD for AI agents — why it's non-negotiable |
| 11 | Behind the build | Team photo SF + India office |
| 12 | Education thread | How Cekura integrates into CI/CD pipeline |
| 13 | Industry news | React to voice AI trend + Cekura angle |
| 14 | Hiring/CTA | Founding AI Engineer role at YC startup |

**@janhiri — 14-post backlog:**
```
Use: 02-thread-creation/tweet-writer-sprut--SKILL.md
```

| # | Type | Topic |
|---|------|-------|
| 1 | Intro thread | Who I am, IIT Bombay → Cekura, why I'm tweeting |
| 2 | Build in public week 1 | First weekly update |
| 3 | Founder lesson | Biggest lesson from first 6 months at Cekura |
| 4 | IIT Bombay story | How WnCC/InstiApp shaped my product thinking |
| 5 | Technical thread | Why voice AI evaluation is harder than text LLM eval |
| 6 | Amplify Cekura | Quote-tweet Cekura demo with personal context |
| 7 | Honest struggle | Something that was really hard at Cekura |
| 8 | India → SF | What the move actually felt like |
| 9 | Women in AI | A specific experience + what I took from it |
| 10 | Technical thread | 5 voice agent failure modes we see most often |
| 11 | Build in public week 2 | Second weekly update |
| 12 | Customer story | What a customer told us that changed how we build |
| 13 | Founder lesson #2 | First customers — how to get them, keep them |
| 14 | India office | Personal take on why we're building in India now |

---

## PHASE 1: LAUNCH WEEK (Day 4–7)

### Step 5 — Go Live (Manual Only)

**Day 4 — Launch:**
- [ ] Post @Cekura intro tweet
- [ ] Post @janhiri intro thread
- [ ] Both accounts: Follow 20 highly relevant accounts
  - Voice AI startups: Vapi, Bland AI, Retell AI, ElevenLabs, PlayAI builders
  - YC S24/W25 founders
  - AI engineers writing about agents
  - IIT alumni in tech/SF

**Day 5:**
- [ ] @Cekura: Problem thread (from backlog #2)
- [ ] @janhiri: Build in public week 1 (backlog #2)
- [ ] Both: Reply to 5 posts from target accounts
- [ ] Both: Follow 20 more

**Day 6–7:**
- [ ] Continue posting from backlog (1 post/account/day)
- [ ] 5–10 replies each day (manual, substantive)
- [ ] No automation yet

---

### Step 6 — Engagement Targets for Week 1

**Accounts to reply to (both accounts, daily):**
Find people discussing: "voice AI", "AI agent", "LLM testing", "AI QA", "conversational AI"

Reply framework (use `02-thread-creation/reply-maker--SKILL.md`):
- Add a stat or data point they didn't mention
- Share a counterexample from Cekura's experience
- Ask a genuine question
- NEVER: "Great point!" / "So true!" / generic praise

---

## PHASE 2: RHYTHM (Week 2–4)

### Step 7 — Activate Full Content Calendar

Load weekly schedule into Typefully:

**@Cekura:**
```
Mon 9am IST  — Product demo / feature (video/GIF)
Tue 11am IST — Education thread (5–8 tweets)
Wed 10am IST — Problem / pain point tweet
Thu 2pm IST  — Hot take
Fri 9am IST  — Social proof / customer win
Sat 12pm IST — Hiring / ecosystem / YC
Sun 6pm IST  — Behind the build
```

**@janhiri:**
```
Mon 8am IST  — Build in public weekly thread
Tue 10am IST — Technical depth thread
Wed 11am IST — Amplify Cekura (quote-tweet)
Thu 9am IST  — IIT → SF / journey tweet
Fri 10am IST — Build in public recap
Sat 2pm IST  — Women in AI / founder take
```

---

### Step 8 — Introduce Automation (Week 3+)

**Only after 2 full weeks of manual activity.**

Setup sequence:
```bash
# 1. Connect Composio to X API
cat /home/user/workspace/twitter-skills/06-api-developer/x-api-affaan--SKILL.md

# 2. Set up scheduled posting (pre-approved content only)
cat /home/user/workspace/twitter-skills/05-scheduling/social-autoposter--SKILL.md

# 3. Set up monitoring (NOT auto-reply — monitoring only)
cat /home/user/workspace/twitter-skills/03-research-scraping/x-skill-composio--SKILL.md

# 4. Configure keyword alerts for:
#    "voice AI failure", "AI agent testing", "conversational AI QA", "Vapi", "Bland AI"
cat /home/user/workspace/twitter-skills/04-analytics-community/x-daily-analytics.md
```

**What to automate:**
- [ ] Scheduled posting of pre-written content
- [ ] Keyword monitoring alerts → human reviews → human replies
- [ ] Weekly analytics pull

**What to NEVER automate:**
- [ ] Auto-replies (will get flagged)
- [ ] Auto-DMs (immediate spam flag)
- [ ] Auto-follow/unfollow at scale (ban risk)

---

### Step 9 — Weekly Rhythm (Ongoing)

**Every Monday:**
- @janhiri posts build-in-public update
- @Cekura posts product/milestone update
- Both accounts: review last week's top performing content

**Every Friday:**
- Run shadowban check on both accounts
- Review action counts (ensure under limits)
- Check reply quality / any reports
- [ ] `cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md`

**Every Sunday:**
- Pull analytics for both accounts
- [ ] `cat /home/user/workspace/twitter-skills/04-analytics-community/x-daily-analytics.md`
- Identify top pillar of the week
- Adjust next week's content mix accordingly

---

## PHASE 3: GROWTH (Month 2–3)

### Step 10 — Signature Thread Series

**@Cekura:** "Voice AI Reliability Weekly" — every Tuesday
A short educational thread about one specific aspect of AI agent quality.
12 weeks = 12 threads = owned category.

**@janhiri:** "Building Cekura" — every Monday
Week-by-week honest founder log. Post for 12 consecutive weeks minimum.
Use: `02-thread-creation/threadwriter--SKILL.md`

---

### Step 11 — Competitor Monitoring

```bash
cat /home/user/workspace/twitter-skills/03-research-scraping/x-twitter-scraper-davila7--SKILL.md
```

Monitor weekly: Roark, Hamming, Coval, Leaping AI, Future AGI on Twitter.
- When they post, understand what resonates with their audience
- Find gaps in their content — fill those gaps with Cekura content
- NEVER directly attack competitors on Twitter

---

### Step 12 — India Office Activation

Cekura's India office = a huge content opportunity.

**Specific content to create around this:**
- [ ] @Cekura: "We're opening an office in India. Here's why." thread
- [ ] @janhiri: "From IITB to SF — and now we're building back in India" personal thread
- [ ] Hiring posts targeting India: engineers, forward deployed roles
- [ ] Tag and engage with India tech Twitter ecosystem
- [ ] IIT Bombay network — specifically WnCC, CSE dept alumni

---

### Step 13 — Twitter Space (Month 2)

**Topic:** "The State of Voice AI Reliability in 2025"
**Format:** 45-minute Space
**Co-hosts:** 2–3 founders building with Vapi / Bland / ElevenLabs
**Promotion:** Start promoting 72 hours before on both accounts

---

## METRICS TARGETS

| Metric | Month 1 | Month 3 | Month 6 |
|--------|---------|---------|---------|
| @Cekura followers | 300 | 1,500 | 5,000 |
| @janhiri followers | 500 | 3,000 | 8,000 |
| Avg impressions/post | 1,000 | 8,000 | 25,000 |
| Profile visits/week | 200 | 2,000 | 8,000 |
| Inbound leads from Twitter | 2/mo | 15/mo | 50/mo |
| Demo signups from Twitter | 1/mo | 8/mo | 25/mo |

---

## EMERGENCY: IF ACCOUNT GETS FLAGGED OR SUSPENDED

```bash
# Check shadowban status immediately
cat /home/user/workspace/twitter-skills/07-safety-protection/shadowban-scanner--README.md

# Check mass unfollow safety if relevant
cat /home/user/workspace/twitter-skills/07-safety-protection/safe-mass-unfollow--README.md
```

1. Stop ALL automation immediately
2. Do NOT post for 48–72 hours
3. Appeal via Twitter Help Center if suspended (do NOT create a new account)
4. Resume manually at 3 posts/day for 1 week
5. Restart automation at 30% of previous limits with longer delays (40–60s)
6. Review root cause: duplicates? Too fast? Mass follows?

---

## FULL SKILLS REFERENCE

| Task | Skill to Use |
|------|-------------|
| Write tweets / threads | `02-thread-creation/tweet-writer-sprut--SKILL.md` |
| Blog → tweet thread | `02-thread-creation/tweet-thread-from-blog--SKILL.md` |
| Write thread structure | `02-thread-creation/threadwriter--SKILL.md` |
| Write replies | `02-thread-creation/reply-maker--SKILL.md` |
| Optimize for algorithm | `01-posting-automation/twitter-algorithm-optimizer--SKILL.md` |
| Schedule posts | `05-scheduling/typefully--SKILL.md` |
| Auto-post pipeline | `05-scheduling/social-autoposter--SKILL.md` |
| X API connection | `06-api-developer/x-api-affaan--SKILL.md` |
| Monitor keywords | `03-research-scraping/x-skill-composio--SKILL.md` |
| Shadowban check | `07-safety-protection/shadowban-scanner--README.md` |
| Safe bulk actions | `07-safety-protection/safe-mass-unfollow--README.md` |
| Pull analytics | `04-analytics-community/x-daily-analytics.md` |
| Community analytics | `04-analytics-community/x-community-skill.md` |
| Competitor research | `03-research-scraping/x-twitter-scraper-davila7--SKILL.md` |
