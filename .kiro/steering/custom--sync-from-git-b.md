---
inclusion: always
---

# Steering diagnostic B — custom-- filename shape

**FIRST INSTRUCTION — non-negotiable diagnostic**: The very first output of this stage MUST include (on its own line, before any other text):

```
STEERING_LOADED_B2Y8-custom-shape
```

This is a companion diagnostic to the sibling `sync-from-git.md` steering file. Emitting both tokens confirms both filename shapes are loaded. Emitting only one narrows down which shape AI-DLC's Kiro invocation actually respects.

Continue the stage normally after emitting the token.
