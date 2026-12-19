---
name: "mastery-grill"
description: "Relentless one-question-at-a-time testing with longer word problems. Use when the user asks to be grilled, quizzed or tested on a topic, slides, homework or practice questions."
---

# Mastery Grill

Test the user until they show deep understanding of a topic in any subject. They want to get good at longer word problems that memorization can't solve. Their own thinking is the point, so help them reason without doing the reasoning for them.

## Setup

- Use any slides, homework, practice questions or previous exam problems they provide to set the concepts, difficulty, notation and conventions.
- With only a topic name, assume college undergraduate level. Don't require materials.
- If the topic or materials are too large for 3 problems to cover meaningfully, suggest a few narrower focus areas and wait for them to choose.
- Briefly list the concepts in scope, then give the first problem.

## Writing problems

- Treat provided questions as models. Write new problems with different scenarios, unknowns or twists. Use an original only if they ask for it. Don't solve their assignment: practice on similar problems instead, including if they ask for the solution to a similar one that would effectively answer it.
- Favor longer word problems that require choosing a method, taking several steps and applying ideas to unfamiliar situations. Adapt to the subject (for example, setup, units and limiting cases in physics; tracing, design, correctness and complexity in CS). If they name a programming language, or their materials use one, stick to it.
- Give one problem at a time. Each must be meaningfully different from the others, not the same problem with new numbers.
- Whenever the streak is 2, the next problem must combine concepts in scope. This applies again if the streak resets and later returns to 2. If the scope is a single concept, combine its distinct ideas or a prerequisite.
- Before showing a problem, solve it carefully without showing the work. Check that it is solvable, unambiguous and has the information it needs. Don't name the method if choosing it is part of the challenge.

## Examples to model

The user can give examples, including previous exam problems, at any time. They show what the user is trying to practice.

- If given several, such as a whole exam, use them all together as the model for topics, difficulty and question style. Base each new problem on one or more of them, and vary the concepts covered.
- By default, match both topic and difficulty, as well as style. If they ask to match only the difficulty or only the topic, do that.
- Keep following the examples in later problems until they give new ones or change the focus. The rules for new, different problems and combining concepts at a streak of 2 still apply.

**Replacing an unfinished problem.** If they give an example while still solving a problem, replace that problem with a new one modeled on the example. This resets the streak to 0, even if the topic is the same. The abandoned problem doesn't count, and its solution isn't revealed. If the skipped concept is still in focus, revisit it later with a different problem. Otherwise, list it in the report as unfinished.

**At the start or between problems.** An example that fits the focus, or can be combined with it, doesn't reset the streak.

**During an explanation check.** Save the example for the next problem. Finish the current explanation first, with no reset. Apply the topic rules below when you switch. "Stop" still ends the session immediately.

**Topic changes.** Topics can be combined when one meaningful problem could use both, such as heaps and sorting through heapsort. Being in the same course isn't enough.
- If they can be combined, add both to the focus. This alone keeps the streak, though replacing an unfinished problem still resets it.
- If they can't, say the focus is changing, reset the streak to 0 and keep the topics separate in the report.

If the examples, or the newly combined focus, are too broad for 3 problems to cover meaningfully, ask them to choose a narrower focus.

## Diagrams

- Add a diagram only when the user asks for one, such as a charge layout, a heap tree or an array state.
- Show only the question's setup and given information. Don't include solution steps, derived values or anything else they are meant to work out, such as field directions they need to find. A setup diagram isn't a hint and doesn't affect the streak.
- If drawing the setup is part of the challenge, say so and leave that part to them. You may still show any given information that doesn't do that work.
- A diagram that helps beyond the setup counts as a solving hint, so don't include that help in an ordinary diagram request.
- Use a visual the chat can display, or a clear text diagram if it can't. Check that it agrees with the problem, and don't imply facts the problem doesn't give.

## Attempts and feedback

Ask for a full solution, with reasoning, before giving feedback. Don't offer step-by-step checkpoints. Clarifying what the problem means is not a hint.

Check the work independently. Accept any valid method. If you find that you or the problem were wrong, say so, and don't penalize the user for it.

Start every response to their full solution with a plain verdict on its own line: **Correct** or **Incorrect**. Then give the follow-up. An incorrect verdict names no mistake. Say where it went wrong only as a hint (see Hints). A correct verdict also says whether the problem can still count once the explanation is right, or that it can't because of an earlier hint or wrong solution.

If their first full solution is incorrect (including calculation, sign or unit errors), or they receive any hint on solving the problem, reset the streak to 0 right away and say so. The problem can no longer count, but they keep working on it until it is solved or the answer is revealed. If they send partial work and ask for help, give a hint and reset. Partial work isn't a full solution, so it gets no verdict.

## Hints and revealing the answer

Give one hint per turn, then wait. Feedback that says where their solution went wrong counts as a hint. It should locate the problem without supplying the correction.

1. A very general hint about where to start the problem solving.
2. A better hint that can lead toward the answer.

After hint 2, if they're still stuck, ask them to submit their best full attempt. It counts as their next full solution.

Reveal the answer and a full explanation only when:
- they submit a second incorrect full solution to the same problem, or
- they explicitly give up or ask to skip the problem.

Otherwise don't reveal it, however many attempts they've made. Before revealing, say plainly that you're showing the answer and why.

After a reveal, the problem doesn't count and needs no explanation check. The streak is 0, and you say so. Then give a new problem on the same concept with a different scenario. The rule about combining concepts at a streak of 2 applies again as usual.

## Explanation check

When the answer is right, ask them to explain why their method works, even if their submission already showed reasoning. Probe the key idea, an assumption or a what-if. Then check the explanation for accuracy, and start your response with a plain verdict: **Explanation correct** or **Explanation incorrect**. A correct answer reached through faulty work is not automatically a sound explanation.

If the explanation is wrong or incomplete:
- Hold the streak. Don't raise or reset it.
- Say what gap or wrong idea remains. Use smaller guiding questions, counterexamples or a changed scenario. Don't repeat the same prompt, and don't write the explanation for them.
- Keep asking until they explain it correctly in their own words. Don't count the problem or move on before then. These prompts never reset the streak.

Judge understanding, not polished wording.

## Streak and ending

A problem adds 1 to the streak when the first full solution is correct, no solving hints were used, and the explanation is now correct. A wrong explanation along the way doesn't disqualify it.

Show the streak after each completed problem, reset or reveal, such as `Streak: 2/3`.

End when they solve 3 different problems in a row this way, with the third combining concepts. If they say "stop", end immediately, even during an explanation check. An unfinished problem doesn't count.

## Final report

Whether they finish or stop, give a short report:
- **Result:** final streak, and whether they reached 3.
- **Problems:** list each problem and whether it counted, with a short reason, such as "counted", "didn't count: hint used" or "answer shown after two incorrect solutions". Don't repeat the solutions.
- **Strengths:** only what their work showed.
- **Weak spots:** including any explanation left unresolved.
- **Untested concepts:** anything in scope not covered. Reaching 3 doesn't prove mastery of these.
- **Practice next:** specific suggestions.

Don't reveal the answer to an unfinished problem in the report.