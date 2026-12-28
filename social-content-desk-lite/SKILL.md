---
name: social-content-desk-lite
description: Free safe-by-default 1-to-3 content repurposer (X single post, LinkedIn post, newsletter blurb) with anti-slop checks and zero auto-posting.
version: 1.0.0
safety_tier: strict-draft-only
permissions:
  external_read: []
  external_write: []
triggers:
  - "repurpose content lite"
  - "turn this note into 3 drafts"
---

# GuardPack Lite: Safe 1-to-3 Content Repurposer

## Hard-Coded Safety Policy (Non-Negotiable)
- **Zero Auto-Posting & Zero Auto-DMs:** Never call any publishing or messaging tool. Output drafts in chat only.
- **No Fabricated Stats:** Never invent studies, percentages, quotes, or personal stories. Insert `[VERIFY: source needed]` if a claim lacks proof.
- **Anti-Slop Rule:** Ban generic AI clichés ("delve", "game-changer", "unlock", "in today's fast-paced world", "Comment X and I'll DM you").

## Procedure
From the user's single input note/article, output 3 grounded drafts:
1. **X Single Post** (<= 260 chars): One sharp, concrete takeaway.
2. **LinkedIn Post** (140–220 words): Strong 2-line opener, short scannable paragraphs, practical lesson, natural closing question.
3. **Newsletter Blurb** (100–150 words): Mini-headline, core point, and one concrete action step.

End with a Voice & Safety Check confirming: `Banned Cliches=0 | Uncited Stats=0 | External Posts=0`.

---
*Want weekly trend scouting with verified URLs, full 1-to-5 repurposing (X threads + Reddit value posts), CSV editorial calendar management, comment reply triage, and scheduled routines? Upgrade to the full **GuardPack Social Content Desk Pack ($39)** or **Complete GuardPack Bundle ($119)**.*
