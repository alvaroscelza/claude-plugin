---
name: wizard
description: Guide the user through steps only they can perform, as a short numbered list. Use when the user must act in a third-party dashboard, create an account, enter a secret or credential, or click through any UI the agent cannot reach. Don't use it for steps the agent can perform itself.
---

Do every step you can yourself first. Hand the user only what needs their hands: their accounts, their passwords, their screen.

Give the steps as a numbered list:

1. One action per step: where to go, what to click or type.
2. Name each button, menu and field exactly as the UI shows it, in bold. Verify the names against the product's current docs or the user's screenshot; never guess navigation. If you could not verify a name, say so in that step.
3. When two places look alike, name the one to use and the one to avoid (for example, runtime "Variables and secrets", not the build variables).
4. No explanations, no background, no alternatives. Only the action and where.
5. Never ask the user to run commands: they work only on the web.

When the next step depends on what the user will see, stop there and ask for a screenshot before giving more steps.

End with how the user can check it worked, then check it yourself where you can.
