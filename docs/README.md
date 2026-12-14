# Developer Docs

> **TL;DR:** it's a wild ride of a debugging path — six script versions, one existential crisis about UCI flags, and a finale where you yeet interface-disabling out of the codebase entirely. 😄

The full debugging saga, condensed into one doc:

- **Phase 1–2:** design, ShellCheck cleanup, and the "why is every ping failing" mystery (busybox strikes again)
- **Phase 3:** the three logic bugs — state awareness, timing drift, redundant failovers
- **Phase 4:** the big one — the soft-off bug where failback could *never* happen, ending in the Version 6 restructure
- **Phase 5:** the procd init service trap drama, resolved with `exec` + TERM
- **The finale:** pragmatic revert to Version 4 with interface-disabling gone, plus the 7 hard-won lessons
