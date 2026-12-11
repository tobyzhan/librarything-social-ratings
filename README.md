# Do friends help predict book ratings?

**CSE 158 (UC San Diego) final project · Jeremy Cheng and Toby Zhang**

LibraryThing is a book-cataloging website where members rate books from 0.5 to 5 stars and can connect with other members. We asked one question: **if you know who someone's friends are, can you predict their star ratings more accurately?**

- 🎥 **Demo video:** [cse158_final_video.mp4](https://drive.google.com/file/d/1dqmA5vx-jYKTvGHtD_WNjtlkoZ9YqocP/view?usp=sharing)
- 📓 **Workbook:** [workbook.html](workbook.html) (open in a browser; all figures and tables are embedded) or [workbook.ipynb](workbook.ipynb)

## The short answer

- **For users we already know well, friends barely help.** Adding friends to matrix factorization lowered test RMSE from 0.8615 to 0.8613, about 0.03%. The gain is statistically reliable but far too small to notice.
- **For brand-new users, friends help more.** A fallback that borrows friends' rating habits lowered RMSE by about 2.7% for new users who have friends with ratings.
- **Tailoring the mix per user didn't help.** A blend that learned per user how much to trust the friend-based model did no better than one fixed mix.
- **The friendships themselves matter only when used directly.** Through the social penalty alone, randomly shuffled "friends" gave most of the same gain. When friends were used directly (a friend's rating of the same book, friend features, or friend counts for ranking), real friends beat shuffled ones.

## What we did

1. **Data.** About 1.4 million cleaned ratings plus the friend graph. The training set covers about 66,000 users and 334,000 books. The ratings are very sparse: users have rated only about 0.005% of the possible user–book pairs, and only about 31% of training users have a friend.
2. **Evaluation.** RMSE as the main metric, with MAE and user-weighted RMSE as checks. We used an 80/10/10 random split and a date-based split for new users. Every model was settled on validation data before the test set was scored once. Gains are judged with a paired bootstrap over users (2,000 draws, 3 seeds).
3. **Models.** Built step by step:
   - global mean;
   - user and book biases;
   - matrix factorization (MF);
   - social MF, which adds a penalty pulling friends' taste vectors together;
   - a constant and an adaptive blend of MF and social MF;
   - a friend-based fallback for new users.
4. **Controls.** Degree-preserving shuffled graphs keep each user's number of friends but randomize who they are. This tests whether the specific friendships matter.
5. **Follow-ups (exploratory, added after the main results):**
   - E1: are friends alike?
   - E2: a friend's rating of the same book.
   - E3: users made sparse on purpose.
   - E4: friend features in a ridge model.
   - E5: friends in BPR ranking.

The workbook covers each part in detail: the predictive task, data and exploratory analysis, modeling, evaluation, and related work.

## About this repository

This repo holds the final submission only: the executed workbook and this README. The workbook's code cells read saved result files from the full project codebase, so rerunning it here won't work. The HTML version already shows every output.

**Data:** the LibraryThing dataset from [Julian McAuley's dataset page](https://cseweb.ucsd.edu/~jmcauley/datasets.html), introduced in Zhao, McAuley, and King (2015).
