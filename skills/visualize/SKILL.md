---
name: visualize
description: "Draw a diagram of the thing under discussion — process change, flow, architecture, or state — following the current project's preferred visualization setup or the session's native visualizer tool when available, grounded in the real code and anchored to file:line. Use when the user asks to visualize a change, a process, a flow, or architecture; use verify-responsive to check a running UI at a viewport width."
argument-hint: [what to visualize — optional]
---

The optional input is the text supplied with this skill invocation, through a slash command or a plain-language request. If none was supplied, follow the no-input behavior below.

Show me **the supplied input** visually — or, if that's empty, whatever is currently on the table in this conversation. Skip the preamble, keep the prose short, and pick the *smallest* diagram that makes the point.

**Draw what's there, not what you'd expect to be there.** A diagram launders a guess better than prose ever could: boxes and arrows read as *verified* even when nobody opened the file. Prose hedges out loud ("it probably calls…"); a flowchart just asserts. That makes an ungrounded visual the most expensive thing you can hand someone — they'll build on it for weeks.

So, before drawing:

- **Read the code you're about to draw.** The actual files, in this repo, this session — not the neighbors, not the pattern this framework "usually" follows, not a version of it you remember. If the diagram has five nodes, you opened five things.
- **Anchor every node.** Participants, boxes, tree entries, and call-stack frames name a real `path/to/file.ts:42`. A node you can't anchor is a node you didn't verify.
- **Tag what you didn't open — `ASSUMED`.** Sometimes a branch matters to the shape but you haven't read it (an upstream SDK, a path that's out of scope). Draw it, mark it `ASSUMED`, and say what would confirm it. Never quietly complete the picture; a diagram that's 90% verified and 10% invented, unmarked, is 100% untrustworthy.
- **Draw the current shape before the proposed one — and trace it with the real input.** If the point is a change, the "before" side comes from the code as it is today, not as you'd have written it. An anchor proves the node exists; it does not prove the arrow fires. Before drawing a current shape for input X, carry X itself through every lookup, guard, and branch on the path — the registry has that key, the config applies to it, the early return isn't taken. If the trace dead-ends, the dead end *is* the current shape: draw the failure, not the flow you expected. And a node whose annotation contradicts the diagram's own conclusion is a node you haven't reconciled — resolve it or prune it before shipping the picture.

**Draw diagrams, not code diffs.** "Show me this change" is usually a question about the *process*: what now happens differently, for whom, in what order. The code diff is how the change was made; the diagram is what it means. So when the topic is a change, draw the before and after of the behavior in the actor's words (the user, the agent, the system), and hang the `file:line` anchors on each step. Drop to code-level diagrams (architecture, module boundaries, call or component trees) only when the question is about how the code is wired, or when asked. Don't reply with raw code diffs or source snippets — if the user wants a diff, `git diff` already exists.

### Project preference and native renderer first

**1. Follow the current project's way to visualize, if it has one.** A project may already define its preferred way to visualize concepts, flows, or before/after changes — in its `CLAUDE.md` / `AGENTS.md`, a project skill, or repo docs. When it does, `/visualize` is the trigger for that project default: use it, while keeping the grounding rules above (`file:line` anchors, `ASSUMED` tags, real-input tracing).

**2. Otherwise, use the session's native visualizer tool when one is available.** Before choosing a syntax, check what tools and skills this session actually gave you — including deferred tools listed only by name until you load them, not what harnesses usually ship:

- **Claude Desktop** → Artifacts
- **Ateam** → Pages (e.g., `show_page`)
- **Other harnesses** → any native artifact, page, or canvas publisher, document tool with diagram blocks, or whiteboard connector

Also check for any drawing or diagramming guidance the harness ships for that tool (such as `artifact-diagramming`, `dataviz`, or rendering notes in the tool's own description).

**Use the best language the visualizer supports for the concept.** Don't downgrade to ASCII art or a fenced code block when a native visualizer is available. If the tool supports **HTML/SVG** (like Pages or Artifacts) and HTML/SVG is the clearest, most efficient way to represent the concept — a flow, before/after comparison, architecture map, state machine, or layout — use HTML/SVG. If it renders **Mermaid** (or JSX, Excalidraw, etc.) and that's the cleanest fit for the diagram, use that.

**3. When no project preference or native visualizer applies** (a plain terminal like Claude Code CLI, a shell, a plain log): a terminal has no diagram renderer — a `mermaid` fence there prints raw source code, which is strictly worse than plain text. Draw *text diagrams that are already the picture* (box-drawing flows, sequences, trees). Reach for a `mermaid` fence only when the output lands somewhere that actually renders it (a `.md` file read on GitHub, a markdown viewer with Mermaid support). For a concept too rich for text with no native visualizer, write one focused HTML file and open it locally:

```
Bash(open path/to/visualize-{description}.html)
```

**Regardless of which path above you use:**

- **If several visualizers qualify, use the one that reaches the user where they're looking**, preferring one the project or harness instructions name for showing things.
- **Load and follow the renderer's drawing guidance, if any** — format, theming, size limits. Guidance written for one page tool may still cover another HTML page, so check what it says it applies to. This skill decides *what* goes in the diagram; that guidance decides *how* it renders there.
- **The grounding rules travel with the diagram.** Put `file:line` anchors and `ASSUMED` tags directly on the rendered nodes, not only in the chat reply. A polished diagram looks even more verified than text, so it needs the tags more.
- **Uploading is publishing.** A visualizer that hosts the page or sends it to a service takes what you drew off the machine. Follow that tool's own rules on when it may be used and when it may publish. If they say nothing and the repo is private, ask first.
- **Running as a subagent, hand the diagram back.** Your reply goes to the agent that spawned you, and a user-facing visualizer or `open` command may disrupt what that agent is showing. Return the diagram source or a file path, unless that agent asked you to render or open it.

### Diagram types

Use one, sometimes two, rarely more. Render it in the native visualizer using the best language it supports (HTML/SVG, Mermaid, etc.), or fall back to the terminal-safe text form when there is no visualizer.

- **Process or behavior change (before → after)** — the default for a change. Side-by-side or stacked flows showing what happens before and after in the actor's words, each step anchored to the code that makes it happen.

  Terminal fallback:

  ```text
  BEFORE                                     AFTER
  user submits form (form.tsx:88)            user submits form (form.tsx:88)
    │                                          │
    ▼                                          ├──▶ session page opens right away (form.tsx:96)
  page waits for agent startup                 └──▶ agent starts in background (agent.ts:104)
    │                                                 │
    ▼                                                 ▼
  session page opens                                result streams into open page (use-session-events.ts:9)
  ```

- **Flowchart or state diagram** — branching logic, lifecycles, state transitions, or where a real input dead-ends.

- **Sequence / interaction diagram** — how components, services, or processes talk over time.

  Terminal fallback:

  ```text
  form.tsx:88              daemon.ts:210
       │                         │
       │── send expanded prompt ▶│
       │                         │── spawn agent   agent.ts:41
       │◀──── stream result ─────│
  ```

- **Architecture / module map** — boundaries, ownership, and data flow across services, modules, or layers.

- **Hierarchy (call tree or component tree)** — runtime call order or UI component nesting, when the question is specifically about how the code is wired:

  Terminal fallback:

  ```text
  submitForm            app/form.tsx:88
    createSession       lib/session.ts:12
      persistPrompt     lib/session.ts:31
      launchAgent       lib/agent.ts:104
    navigateToSession   app/form.tsx:96
  ```

### Guidance

Place each diagram next to the short text it supports. Keep only the nodes, calls, states, and boundaries needed to answer the question actually being asked — an exhaustive diagram is a refusal to decide what matters. Prune every node that doesn't earn its place, then say what you left out.

Close with the anchors: the `file:line` list behind the drawing, and any `ASSUMED` node with the one check that would settle it. If the diagram went to a visualizer or a local file, the reply still says where it landed (a link, a path, or the panel it's on), along with the short summary and the anchors, so a reader who never opens it still gets the answer.
