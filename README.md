# The Daily Reflection Tree

A deterministic end-of-day reflection tool built as a DT Fellowship assignment.

## Structure

```
/tree/
  reflection-tree.json    ← Full tree data (44 nodes)
  tree-diagram.md         ← Mermaid diagram of all branching paths
/agent/
  index.html              ← Runnable web agent (open in any browser)
/transcripts/
  persona-1-victor-transcript.md   ← Victor/Contributing/Altrocentric path
  persona-2-victim-transcript.md   ← Victim/Entitlement/Self-Centric path
write-up.md               ← Design rationale (psychology + branching decisions)
README.md                 ← This file
```

## How to Run the Agent

Open `agent/index.html` in any modern browser. No server required. No internet required at runtime. No LLM calls.

```bash
open agent/index.html       # macOS
start agent/index.html      # Windows
xdg-open agent/index.html   # Linux
```

## How to Read the Tree

`tree/reflection-tree.json` is the authoritative data structure. Every path through the conversation can be traced without running any code:

1. Start at node `id: "START"`
2. Follow `target` for auto-advancing nodes (start, bridge, reflection)
3. For `question` nodes: employee picks an option → follow to next decision or target
4. For `decision` nodes: match the answer against `rules[].match` arrays → follow matching `target`
5. `signal` fields accumulate into axis tallies used by the summary node

## Tree Statistics

| Metric | Count |
|--------|-------|
| Total nodes | 44 |
| Question nodes | 14 |
| Decision nodes | 9 |
| Reflection nodes | 9 |
| Bridge nodes | 2 |
| Summary nodes | 1 |
| Start/End nodes | 2 |
| Options per question | 4 |
| Possible paths | 12 distinct paths |
| Axes covered | All 3 (Locus → Orientation → Radius) |

## Design Principles

1. **No LLM at runtime.** The agent makes zero API calls. All branching is lookup-based.
2. **Deterministic.** Same answers → same path → same reflection, every time.
3. **No moralizing.** Every reflection path is written to open a door, not assign a grade.
4. **Interpolation, not generation.** Reflections reference earlier answers via `{nodeId}` templates.

## Psychological Frameworks

- **Axis 1 (Locus):** Rotter's Locus of Control (1966) + Dweck's Growth Mindset (2006)
- **Axis 2 (Orientation):** Campbell et al.'s Psychological Entitlement (2004) + Organ's OCB (1988)
- **Axis 3 (Radius):** Maslow's Self-Transcendence (1969) + Batson's Perspective-Taking (2011)
