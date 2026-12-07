# Everything I Called an "AI Agent" Was Actually a Workflow

In 2025, I thought I was building AI agents. I wasn't. Every one of them was an LLM workflow.

## What I believed

My idea of an agent was simple: take an LLM, attach some tools, and let it talk to other LLMs that also have tools. That makes it an agent. Multiple such agents together make a multi-agent system.

So that's what I built.

One LLM breaks the goal into tasks. My code runs each task. Some tasks call an LLM with tools. A final LLM call combines everything.

It looked smart. A different goal gave a different plan, so I was sure it was an agent.

## The moment it clicked

Imagine you give an AI this goal:

"Fix the bug where the checkout page shows the wrong total."

**My version:**

1. The LLM writes a plan: find the checkout code, fix it, and run the automatic checks to make sure the app still works.
2. My code runs these steps in order.
3. A final LLM call writes a summary.

Now, say the fix makes the total correct but quietly breaks the discount feature in another file.

My system would never notice because the plan was written once and never reviewed again. The summary would simply say, "Done."

**How an agent (like Claude Code) works:**

1. It runs the checks and reads what failed.
2. It finds the code behind the wrong total and fixes it.
3. It runs the checks again. Now a different check fails: the discount feature.
4. It opens the discount code and sees that it depended on the code it just changed.
5. It fixes that too, runs everything again, sees all checks pass, and stops.

Nobody could have written steps 4 and 5 in advance. Each step depended on what the previous step found.

Same model, same tools. The only difference is who controls the path.

## The real difference

**In a workflow, your code decides what happens next. In an agent, the LLM decides.**

Here's the test I use now:

> Does the LLM choose its next step based on what the last step found, and does it decide on its own when to stop?
> 

If yes, it's an agent. If the path was fixed before any result came in, it's a workflow, however smart the plan looks.

An agent runs a loop: pick an action, use a tool, look at the result, check if the goal is met, and repeat if it isn't.

The goal gives the agent both its direction and its finish line. A vague goal means it may never know when to stop.

## Three things that fooled me

Looking back, I was judging my systems by the number of tools, LLM calls, or steps, not by who was actually in control.

There were three things I misunderstood.

**1. "It has a loop, so it's an agent."**

Not always.

Say you ask an LLM to write a short answer, and your code checks whether it's under 100 words. If not, it asks again, up to three times.

That's a loop, but you chose the retry count and when to stop. The LLM doesn't control the loop, so it's still a workflow.

**2. "The LLM writes the plan, so it's an agent."**

This was my exact mistake.

A planner LLM that creates a list of tasks, followed by code that runs them, is called *plan-and-execute*.

The plan is frozen once it's written. If a task fails or finds something surprising, nothing reacts unless I have coded that reaction myself.

So, "the same goal can lead to different actions" is not what makes an agent. A planner workflow can do that too.

**3. "The input is messy, so I need an agent."**

This one took me a while.

Emails written in a hundred different ways are messy, but that only means you need an LLM.

A single LLM call inside a fixed step can handle messy input just fine.

An agent is for a messy path, not messy input.

Adding more tools, more steps, or a loop doesn't automatically make something an agent. What matters is whether the LLM decides the next step based on what it just found and decides when the job is done.

I still build workflows, and I'm fine with that. Knowing what I actually built makes me better at deciding what to build next.

But that raises another question: **When should you use an AI agent, and when is an LLM workflow enough?**

## When should you use an agent or a workflow?

The short answer:

**Use a workflow when you know the steps. Use an agent when you can't know the steps until you start.**

Before I build anything now, I try to write the steps down as a diagram.

If I can write them down, and they stay the same for almost every input, it's a workflow.

If I keep writing "it depends on what it finds," that's a sign that I might need an agent.

Let's look at two examples.

### Task 1: Sorting support emails

Every email goes through the same steps:

1. Read the email.
2. Pick a category: billing, bug, or refund.
3. Pull out the order number.
4. Send it to the right team.

The content of each email is different. The steps never are.

The LLM is useful at each step because it understands messy text far better than any rules I could write. But my code can still decide the path.

This is a workflow.

What would an agent add here? The same result, only slower and more expensive. And once in a while, it might decide to do something "helpful" that nobody asked for.

### Task 2: Fixing the checkout bug

Let's go back to the checkout example.

The page showed the wrong total. The fix broke the discount feature in another file.

Nobody could have written the step "now go fix the discount code" in advance because nobody knew it would break.

Each step depended on what the previous one found.

This is where an agent makes sense.

## What an agent costs you

An agent's freedom isn't free. Here's what you pay:

- **Money and time.** A workflow takes roughly the same number of steps every time. An agent might take 5 steps or 40, and each one can involve an LLM call.
- **Predictability.** The same input can take a different path tomorrow. That makes it harder to test.
- **Debugging.** When a workflow breaks, you know which step failed. When an agent goes wrong, you have to read its whole trail to find the bad decision.
- **Risk.** An agent acts on its own. If it can delete files or send emails, a wrong choice can have real consequences unless you keep a human in the loop.

With a workflow, you know the cost, you know the steps, and you know where something broke.

An agent is worth it only when that freedom gives you something a workflow can't.

## The questions I ask now

Before building an agent, I ask myself five questions:

**1. Can I write the steps in advance?**

If yes, build a workflow. Stop here.

**2. Does the next step depend on what the last step found?**

If yes, you probably need an agent.

**3. Can the agent see whether it's working?**

An agent needs feedback: a test that passes or fails, an error message, or a page that loads or doesn't.

Without feedback, the loop is just guessing. Claude Code works on bugs because it can run checks and read what failed.

**4. Can it tell when it's done?**

Remember, the goal is the agent's finish line.

"Fix the checkout total" has a clear finish. "Make the code better" doesn't, so the agent may never know when to stop.

**5. Is a wrong step cheap to undo?**

If mistakes are expensive or permanent, keep it a workflow, or make the agent ask a human before it acts.

If a task passes questions 2 to 5, it's a good fit for an agent. If it fails questions 3 or 4, an agent will struggle no matter how good the model is.

## Final thoughts

My rule now is simple: start with a workflow.

When I keep adding "if this happens, then do that" branches and still can't cover all the cases, that's the moment to hand that part over to an agent.

I don't think everything needs to be an agent. Sometimes a simple workflow is all you need.

The important thing is knowing the difference and choosing the right approach for the problem.