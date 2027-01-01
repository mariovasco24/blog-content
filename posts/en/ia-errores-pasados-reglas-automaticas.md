# Turn Your Past Bugs into Automatic Rules with Help from AI

Almost every team fixes the same kind of bug more than once. Someone fixes it, a few months go by and another person repeats it in another file.

Boris Cherny, creator of Claude Code, described a way to break that cycle. He asked the AI to [review the bugs already fixed](https://thenewstack.io/claude-generated-ci-checks/) in his project and write automatic rules that would have prevented them.

## What result he got

The goal was to prevent about 90% of past bugs. According to Cherny, after working overnight the AI reached **between 30 and 40%**, and it struggles to get near the goal.

That figure should be read with care. It is an informal estimate: he did not say how many bugs were reviewed or how they were measured. It is also unknown how much the rules would help with new bugs.

## Why the idea is good

- **The rule always works.** It checks every change, even if nobody remembers the original bug.
- **It does not spend AI on each review.** The AI writes the rule once and then it runs like any other test.
- **It always gives the same answer**, which you cannot expect from a review done by AI.
- **It teaches the team.** The message explains what to do right when it is needed.

## A simple example

In JavaScript, `new Date('2027-01-15')` is read as UTC time. In Colombia, when displayed, it shows January 14. It is a classic bug and easy to repeat.

This ESLint rule detects it:

<pre class="code-block"><code>// eslint.config.js&#10;export default [{&#10;  rules: {&#10;    'no-restricted-syntax': ['error', {&#10;      selector: "NewExpression[callee.name='Date']" +&#10;        "[arguments.0.value=/^[0-9]{4}-[0-9]{2}-[0-9]{2}$/]",&#10;      message: 'This date is read as UTC. Add the time.'&#10;    }]&#10;  }&#10;}];</code></pre>

From then on, writing the date without a time raises an error before it reaches production. With `new Date('2027-01-15T00:00:00')` the rule does not complain and the date displays correctly.

## Who already works this way

The idea was not born with AI. In 2020, the team behind Semgrep found that its logs were showing access tokens. Besides fixing it, they [wrote a rule](https://semgrep.dev/blog/2020/fixing-leaky-logs-how-to-find-a-bug-and-ensure-it-never-returns/) that warns if anyone creates another sensitive column without protecting it.

What is new is that AI can read the whole history and propose many rules at once.

## How to try it in your project

- **Gather 10 to 20 bugs already fixed**, with the change that solved them.
- **Ask for one rule per bug** and for simple options first: types, lint rules or a short test.
- **Check that the rule fails with the old code** and passes with the fixed one. Otherwise it is useless.
- **Start with warnings, not blocks**, to see how many false alarms it raises.
- **Delete the rules that get in the way.** A team that ignores warnings is worse off than before.

A sample text for the AI: "Review these fixed bugs. For each one, tell me whether an automatic rule would have prevented it, write the simplest one and show me that it fails with the previous code".

## Conclusion

Even if you only prevent part of the repeated bugs, the effort is made once and the benefit stays. You don't need a new tool: your history, a linter and the habit of asking, after each fix, which rule would have prevented it are enough.
