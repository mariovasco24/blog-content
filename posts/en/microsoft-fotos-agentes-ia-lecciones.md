# Microsoft Rebuilt the Photos App with AI Agents: 5 Lessons for Your Team

Microsoft rebuilt the interface of Photos, the app that ships with Windows 11, with code written mostly by AI agents. On December 22, 2026 the team [explained how they did it](https://commandline.microsoft.com/photos-app-front-end-rebuilt-with-ai-agents/).

The number that stands out is that the prototype reached **1,021 commits in five weeks**. The most useful part is what they had to change to make that work.

## First, some context

- The idea came out of a hackathon in March 2026.
- The team moved to the new code on March 18.
- The new gallery became the default on Windows 11 on November 16.

The prototype took five weeks. **Reaching users took about eight months.** They also kept their existing data platform, so they did not start from zero.

## Lesson 1: the limit is verifying, not writing

According to the team, agent-written code moves only as fast as it can be checked. That is why the agents opened the app with a test photo library and took screenshots to review their own work.

## Lesson 2: going faster breaks how you work

More code brought more conflicting changes and more breakage. The answer was to reorganize: each person took charge of a complete system across the app, not a single screen.

## Lesson 3: better checks, not longer instructions

When an agent struggled, the team added a tool or an automated check instead of writing more guidance. They also put together about 30 reusable skills and a knowledge base.

One of their principles sums it up: what the agent cannot see does not exist.

## Lesson 4: specialized reviewers

Before each pull request, six automated reviewers worked in parallel. They covered accessibility, localization, design, separation between layers, messaging and SQL queries.

## Lesson 5: be suspicious of small improvements

Agents can present simple measurement variation as an improvement. The team's performance test, with about 47,000 photos, only reports differences larger than that noise.

## What the article does not say

Microsoft does not publish how many people worked on it full time or what it cost. It also gives no quality figures to compare with the previous approach. This is the team's own account, so treat it as experience, not as proof.

## How to apply it on a small scale

1. Pick a part of your project with reliable tests.
2. Give the agent a way to **see the result**: run the app, run tests or take screenshots.
3. When it repeats a mistake, turn it into an automated rule.
4. Keep changes small so a person can review them.

## Conclusion

The commit count is impressive, but it is not the advantage worth copying. The valuable part is the verification system they built around it.

If your team wants to use agents, the first question is not which model to choose. It is **how you will know that what they deliver is right**.
