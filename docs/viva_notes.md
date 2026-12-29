# Presentation and viva notes

## 2-minute talk
1. **Problem.** A Lahore brand gets thousands of comments but does not know which customer needs are inside them.
2. **Data.** 2,400 posts and 14,728 comments about lawn suits, in English, Roman Urdu and Urdu. All simulated.
3. **Engine.** It groups comments by need, groups people by interest, flags unusual posts and suggests next steps.
4. **Web app.** Five tabs answer the five questions. Show the brand filter, then type a comment in "Try a comment".
5. **Main advice.** Test more reels, answer basic questions in the caption, and fix Brand B's late orders first.
6. **Accuracy.** 65% on a fair test of 40 new comments. This is the honest number.
7. **Limitation.** The data is simulated. Real data needs permission and a new check.

## Likely questions
- **Why clustering, not classification?** Classification needs comments that are already labelled. Clustering finds the groups without labels.
- **What is TF-IDF?** It turns a comment into numbers. A word counts more if it is in this comment but rare in the others.
- **How does K-means work?** It places K centres, joins each comment to the nearest centre, moves each centre to the middle of its group, and repeats until little changes.
- **How did you choose K?** I tried 6 to 24 and used the silhouette score. 23 was the smallest that reached 95% of the best score. Groups about the same need were joined, which gives 10 needs and one unclear group.
- **How does it understand Roman Urdu?** A word map joins spellings and translations: qeemat, prise and rate all become "price".
- **How are unusual posts found?** A regression estimates normal likes, comments, shares and views for similar posts. Posts far from that are flagged (robust z-score above 3.5). Bursts of complaints are checked separately.
- **Does a flag mean fake likes?** No. It could be a boosted post, an influencer or fake likes. A person must check.
- **Why are there three tests?** Test A uses simulated comments, which are easy. I used the mistakes in Test B to improve the engine, so I wrote Test C afterwards as a fair test.
- **Why not use real Khaadi or Sapphire comments?** Platform terms limit bulk collection, and people did not agree to have their comments copied. The brief also says not to assume comments can be downloaded.
- **How would this work with Big Data?** Millions of comments could use the same steps in Spark, which also has TF-IDF and K-means.
