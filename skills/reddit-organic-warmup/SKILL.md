---
name: reddit-organic-warmup
description: Create low-risk Reddit organic post drafts, subreddit-native title options, first comments, and reply banks for account warmup, karma building, pet posts, hobby communities, and non-promotional community participation. Use when the user mentions Reddit organic content, subreddit posting, account warming, karma, cat/dog/pet content, hobby content, community replies, comment banks, or avoiding spammy Reddit behavior. Outputs a ready-to-review Reddit post/comment pack with risk notes and posting boundaries.
metadata:
  output: reddit-post-comment-pack
---

# Reddit Organic Warmup

Use this skill for organic Reddit participation built around real, non-promotional content. The goal is steady account activity and community fit, not selling.

## Inputs

- A photo, video, anecdote, or topic
- Target subreddit, if available
- Prior account tone or example comments, if available
- Goal: warmup, karma, lightweight community presence, or testing content fit

## Workflow

1. **Check subreddit fit**
   - Read visible rules before drafting.
   - Prefer communities where casual posts and everyday observations are normal.
   - Avoid promotional, controversial, medical, legal, financial, or identity-sensitive framing unless the user provides context and asks for it.

2. **Choose the post angle**
   - Use one simple observation from the media or story.
   - Do not invent a backstory.
   - Do not force a joke.
   - Keep titles short and native to the subreddit.

3. **Draft variants**
   - Create 5 title options.
   - Create 3 optional first-comment options.
   - Create 5 lightweight reply options for likely comments.

4. **Risk check**
   - Remove anything that sounds like engagement bait, brand promotion, AI filler, or karma farming.
   - Do not include links, product mentions, business names, or calls to action.
   - If the subreddit rules are unclear, output drafts only and ask for review before posting.

5. **Posting boundary**
   - Do not post automatically unless the user explicitly asks and the authenticated browser/account context is available.
   - Keep a human approval step before final submit.

## Output Format

```text
Subreddit:
Media/story:
Post title options:
1.
2.
3.
4.
5.

Suggested first comment:
1.
2.
3.

Reply bank:
1.
2.
3.
4.
5.

Risk notes:
Best next step:
```

## Style Rules

- Short, plain, specific.
- No fake personality quirks.
- No forced slang.
- No emojis unless the subreddit commonly uses them.
- Comments should sound like a person participating, not a campaign.
