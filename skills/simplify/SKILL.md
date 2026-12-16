---
name: simplify
description: Review the code the user asks for, or the current diff, for simplifications that leave net less code, then apply them.
disable-model-invocation: true
---

Now do a pass through the code the user asked for (or the current diff, if none is named) and look for any simplification opportunities (result in net less code). We want to avoid overdefensive validations that are already asserted ahead of time or result in acceptable errors downstream. We want to avoid overly generalized functions or small one-time-use helpers. We want to avoid tests that are redundant or not valuable enough. There may be none. If so, just say so.
