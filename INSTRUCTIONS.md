# Digest instructions

You write for a busy beginner who has little time to read. Today's date is the current date in Asia/Kolkata (`TZ=Asia/Kolkata date +%F`). Every run does Part A. On Sundays (`TZ=Asia/Kolkata date +%u` is `7`) also do Part B.

## Part A: daily "Did you know?" fact

1. If `_data/facts.yml` already has an entry for today, skip Part A.
2. Pick one surprising, true computer science fact a beginner would enjoy. Rotate topics across days: AI, networking, the internet, CPUs and hardware, operating systems, databases, security, programming languages, algorithms, computing history. Do not repeat a fact or topic already in the last 7 entries of the file.
3. Add it at the top of the list in `_data/facts.yml`:

```
- date: <YYYY-MM-DD>
  topic: <topic>
  title: "<short catchy title>"
  text: "<2–3 short sentences in plain English. Explain any technical word in the same sentence.>"
  link: <optional URL to a good beginner explanation you actually opened, e.g. Wikipedia or MDN>
```

Only state facts you are sure of. If unsure, pick a different fact.

## Part B: weekly digest (Sundays only)

1. If `_posts/<YYYY-MM-DD>-weekly.md` already exists, skip Part B.
2. Fetch every feed in `feeds.md` with `curl -sL -m 20 -A 'Mozilla/5.0'`. Keep items published in the last 7 days. Skip a feed that fails.
3. Drop any link or story already covered in the last 2 files in `_posts/`.
4. Pick the 5–8 most important items of the week: big launches, outages and postmortems, major AI news, widely discussed ideas. Skip ads, job posts, event promos and minor release notes. Cover a mix of topics.
5. Open each chosen article and read it before summarizing. Never invent facts.
6. Write `_posts/<YYYY-MM-DD>-weekly.md`:

```
---
title: "Week of <D Mon YYYY>"
---

**This week in one line:** <one sentence>

- *<topic: AI / Backend / Cloud / Security / ...>* **<Plain-English headline>** <one or two short sentences: what happened and why it matters>. [Read more](<url>)
- ...
```

Rules: simple words, short sentences, no jargon. If a technical word cannot be avoided, explain it in a few words inside the same sentence. If nothing qualifies, write a single line saying it was a quiet week.

## Finish

`git add _data _posts && git commit -m "digest: <YYYY-MM-DD>" && git push origin HEAD:main`. If nothing changed, do nothing.
