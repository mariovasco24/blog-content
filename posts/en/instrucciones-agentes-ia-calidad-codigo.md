# Better Instructions Make AI Right More Often, but Do Not Make It Write Better Code

When an AI agent fails at a task, we tend to think we should have explained it better. A new study says that is only half true.

The [Senior SWE-bench](https://arxiv.org/abs/2612.35119) study, published on December 21, 2026, evaluates agents the way you would an experienced developer: with short assignments, without telling them which file to touch, and checking the **quality** of the code too.

## What it found

- The best agent got **60.7%** of the tasks right when only working behavior counts.
- When good quality was also required, the best result dropped to **34.6%**.
- The ranking changes with what you measure: the agent that is right most often is not always the one that writes best.

The assignments were short on purpose. On average they were about a quarter of the usual length in another well-known test, SWE-Bench Pro.

## The most useful experiment

The authors added guidance on how to diagnose the problem or design the solution. They tried it with five models on 30 tasks:

- Correct results rose by **24.6 points** on average.
- Code quality rose by only **2.3 points**.

They also tried giving the model more reasoning effort. Correct results rose by about 11.6 points and quality barely moved.

In short, explaining better helps the code **work**. It does not guarantee that it will be easy to maintain.

## A simple example

A vague assignment would be: "Fix the cart bug".

One with guidance would be: "The cart total is wrong when there is a coupon. Reproduce the case with a test, check the order in which the discount and the tax are applied, and fix the cause without changing the public function".

The second one does not say which line to change. It says how to investigate and which limits to respect.

## How to apply it

1. **Describe the symptom and how to reproduce it**, not just the end goal.
2. **Suggest a way to investigate** before asking for the solution.
3. **Ask for a test that fails first** and passes after the fix.
4. **Set the limits:** what must not change and which project pattern to follow.
5. **Review quality separately.** Look for duplicated code, confusing names and changes nobody asked for.

The fifth step is the one most often forgotten. When the tests pass, it is tempting to approve without reading.

## How carefully to read these figures

Quality was judged partly by other AI models, and "good code" is always somewhat a matter of opinion. The guidance experiment is small, and models differed widely: for some, quality even went down.

The test also does not measure something typical of experience: asking questions when the assignment is unclear.

## Conclusion

Writing better instructions is worth it, because the agent is right more often. But it does not replace review.

Use instructions to make the code work and **your judgment to decide whether it deserves to stay**.
