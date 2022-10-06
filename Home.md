# Zombieland Rules for Software Development
## 1. Cardio

Stay in shape:
- Keep your skills up to date.
- Code something every day, even if you throw it away.
- Refactor frequently.

## 2. Double Tap
Make sure that bug is dead by running the program as a final test.

Proof is proof: don't simply accept it because the unit test passed; or worse yet, don't let your brain fool you into thinking you coded it correctly.

## 3. Beware of Bathrooms
If you are unfamiliar with the code, get familiar before diving in.

- Run the unit tests first to make sure the code is good before you start.
- No unit tests!!!! Write some first. Make sure you aren't walking into a minefield.

Sometimes it's good to:
- Refactor a bit
- Change some of the code to see what it's doing
- Rename some variables that seem to be ill-named
- **NOW**: ROLL IT BACK. All of that was an <u>exercise</u> to gain understanding. It will be easy to reapply what you have learned.

## 4. Buckle Up
Check your unit test coverage and make sure the code you are about to change has unit tests. Use Test-Driven-Development for new code (and any changes you make). Basically, use it whenever you can (and you ALWAYS can!)

## 5. Travel Light
You aren't gonna need it [YAGNI](http://wiki.c2.com/?YouArentGonnaNeedIt)

## 6. Don't Be A Hero
Have someone look at your work. Even if you pair-program, important code should get some sort of review. Pull Requests are great for getting a different
perspective and ensuring everybody knows what is going on.

Also, don't try to "save" everybody by making some sweeping architectural changes on your own. This is not XP's Courage, it's hubris. In general,
sweeping changes that affect a lot of other folks causes a lot of churn.

## 7. Limber Up
Refactor code first. Make the code your are about to work on EASY to work on.

## 8. When In Doubt, Always Know Your Way Out
Change <u>only one thing at a time</u>. By doing this, when something doesn't work, you know what changed; otherwise, you'll be scrambling.

Check in frequently.

More importantly: ROLL BACK frequently. Yes, roll back to a safe point. If you don't roll back at least once a day, you need to increase your Courage

## 9. The Buddy System
Simply put: Two Heads are Better than One.

Program in Pairs, Think in Pairs, Brainstorm in Pairs.

When you work in pairs you not only create higher quality products you also create shared knowledge and experience, which increases stability and fault-
tolerance (more than one person can respond to a situation).

## 10. Check The Back Seat
Look for hidden dependencies before diving in.

Take a look at what calls this method, function, class, service and see what is expected.

Take a look at the unit tests as a guide to understanding the code.

## 11. Enjoy The Little Things
Make a small improvement and check it in.

Does something bother you and won't take long to fix? Fix it now. Over time, those small changes add up.
