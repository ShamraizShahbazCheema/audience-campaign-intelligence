# Data dictionary and provenance

**All records are simulated** by the notebook (`record_type = simulated`). Brand A, B and C are invented. No real comment, username or brand figure was collected. Prepared: December 2026.

**Why simulated?** The brief allows prepared data and warns that public comments may not be freely downloadable. The three sources it lists were not used in this project.

## Table A: `posts.csv` (2,400 posts)

| Column | Meaning |
|---|---|
| post_id, brand, platform | Post, invented brand, and Instagram / TikTok / Facebook |
| campaign | Summer Lawn, 11.11 Sale, 12.12 Sale, Eid Collection |
| content_type | Reel, Product photo, Influencer post, Styling video, Sale announcement, Eid campaign |
| product_category | Lawn suit |
| likes, comments_count | Counters on the post |
| shares, views | Empty when not public |
| days_since_post | Age of the post in days |

## Table B: `comments.csv` (14,728 comments)

| Column | Meaning |
|---|---|
| comment_id, post_id | Comment, and the post it belongs to |
| commenter_id | Invented ID |
| comment_text | Comment |
| language_type | English, Roman Urdu or Urdu (found by the engine) |
| topic | Need found by clustering |
| sentiment | Set from the topic: late order and too expensive = Negative, praise = Positive, the rest = Neutral |
| purchase_intent | Strong, Possible inquiry or None seen (set from the topic) |

Only a sample of each post's comments is included, so a post can have fewer rows here than its `comments_count`.
