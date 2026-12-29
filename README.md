# Pakistan Social Audience & Campaign Intelligence Engine

**Project 3, Big Data Analytics** by Shamraiz Shahbaz Cheema (F2023376245)

### [Open the web app](https://shamraizshahbazcheema.github.io/audience-campaign-intelligence/)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ShamraizShahbazCheema/audience-campaign-intelligence/blob/main/notebooks/Project3_Audience_Intelligence.ipynb)

A clothing brand gets thousands of comments in English, Roman Urdu and Urdu. This engine uses clustering to find what customers need, flags unusual posts, and turns both into marketing steps.

> All data is simulated, and Brand A, B and C are invented. The results show the method. They are not facts about any real brand.

## Five questions, five answers

| Question | Answer in this dataset |
|---|---|
| Which content attracts attention? | Reels (1.64) and influencer posts (1.55). Normal is 1.0 |
| What does the audience want? | 43% ask for basic facts: price, size, delivery, stock or fabric |
| Which patterns are unusual? | 47 of 2,400 posts, such as sudden complaints or likes that jump alone |
| Which needs should the brand address? | Five groups: ready to buy, discount-focused, fans, delivery-concerned, quality and fit checkers |
| What should marketing do next? | Test more reels, put basic facts in captions, and fix Brand B's late orders first |

![What the audience wants](charts/02_needs.png)

## How it works

1. **Clean:** a word map joins spellings and languages, so *qeemat*, *prise* and *قیمت* all become *price*.
2. **Group comments:** TF-IDF and K-means, with the number of groups chosen by silhouette score.
3. **Group people:** K-means on what each person usually asks.
4. **Find unusual posts:** compare each post with the numbers expected for similar posts.
5. **Recommend:** each step has evidence, an action and a test.

## How accurate is it?

| Test | Result |
|---|---|
| A: 14,728 simulated comments | 90% in the right group |
| B: 48 hand-written comments, used to improve the engine | 77%, including all 8 examples from the brief |
| **C: 40 hand-written comments, written afterwards** | **65%** |
| Unusual posts | 43 of 48 hidden posts found, 4 false alarms |

Test C is the fairest guide to new comments.

## Run it

- **Web app:** open the link above, or download the repository and open `index.html`. It needs no installation.
- **Engine:** press the Colab badge, then **Runtime > Run all**.

## Files

| Path | Content |
|---|---|
| `index.html`, `app_data.js` | Web app and its data |
| `notebooks/` | Full engine with outputs |
| `data/` | Posts, comments and data dictionary |
| `charts/`, `results/` | Charts, tables and test results |
| `report/` | Two-page project description (PDF) |
| `docs/viva_notes.md` | Presentation and viva notes |
