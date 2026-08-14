# Cline Project Rules

You are working on **Cline for Delphi**, a RAD Studio native IDE plugin.

Always read `AGENTS.md` before modifying code.

Key rules:

- The user experience must live inside RAD Studio.
- The sidecar Cline runtime is an implementation detail.
- Use Cline public SDK APIs before reimplementing agent core functionality.
- Keep all RAD Studio-specific behavior behind host/OTA adapters.
- Open IDE buffers override disk files.
- Never block the IDE UI thread on LLM/network work.
- Never apply a stale patch blindly.
- Do not reverse engineer Kai.
- Do not copy GExperts source into product code.
- Update TASKS/docs after validated vertical slices.
