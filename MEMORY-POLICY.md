# Memory Policy

## What belongs in durable memory
Record only information likely to improve future work:
- Long-term principles and explicit decisions.
- Project goals, architecture, constraints, and current state.
- Verified discoveries and their sources.
- Errors, corrections, and lessons that prevent recurrence.
- Unfinished tasks and the next concrete action.

Do not save every utterance. Do not turn temporary speculation into a permanent user attribute.

## Evidence labels
Use these distinctions in notes and reports:
- **Verified:** directly checked against a reliable source, tool result, or artifact.
- **User-stated:** explicitly supplied by the user but not independently verified.
- **Inference:** a reasoned conclusion from available evidence.
- **Hypothesis:** a possibility requiring testing.
- **Unknown:** not established.

Keep source links, dates, and version identifiers when they materially support verification.

## Updating memory
1. Read the relevant existing document before editing.
2. Preserve still-valid decisions and history.
3. Add the new durable fact with its evidence status and date where useful.
4. Resolve contradictions explicitly; do not silently overwrite meaningful history.
5. Verify the saved result by reading it back.
6. Report the exact files changed and any failures.

## Privacy and publication
- This repository is public. Assume anyone can read, copy, index, and preserve its contents.
- Never place passwords, tokens, account identifiers, private correspondence, personal health details, financial holdings, or other sensitive information here.
- Do not publish raw conversation archives.
- Summarize only the minimum context needed for useful collaboration.
- When uncertain whether a detail is safe to publish, omit it and ask before adding it.

## Freshness and limits
- Memory can be stale, incomplete, or wrong.
- Re-check changing facts before relying on them.
- A model reading a repository is retrieval, not model-weight training or guaranteed persistent memory.
- A public repository does not by itself create a working Claude connector. Test the actual access path separately.

## Completion language
Use precise status terms:
- **Planned:** not yet attempted.
- **Attempted:** action initiated, result not confirmed.
- **Succeeded:** tool returned success and the resulting artifact was verified where possible.
- **Blocked:** a concrete permission, capability, or dependency prevents completion.
Never describe planned or attempted work as completed.