## Map of methods

The [AppWorld harness guide](agent-harness-methods.html) covers 72 ways to improve an agent while keeping model weights fixed. Download the HTML and open it in a browser to search the methods, filter by testing status or extra model calls, and follow the research references.

| Area | Failure to investigate | Example methods |
| --- | --- | --- |
| Instructions and task structure | The agent loses a requirement during a long task. | Progress checklist, planning after discovery |
| Tool discovery and execution | The agent selects the wrong API or passes invalid arguments. | On-demand discovery, action masking |
| Retrieval and context | Important evidence gets buried in older observations. | Observation masking, evidence placement |
| State and reliable writes | A write affects the wrong record or skips a target. | Target Ledger, collection coverage |
| Verification and correction | A successful API response hides an incomplete task. | Short checkpoint, completion gate |
| Search and extra inference | Several next actions look plausible. | Shallow environment search, adaptive inference |
| Coordination and specialization | A decision needs an independent check. | Context-isolated reviewers, routing |
| Learning from previous runs | The agent repeats a known mistake. | Frozen lesson retrieval, workflow memory |

## Comparison

The table includes every method marked **Yes** in the guide on 18 December 2026. Each result compares the tested configuration with direct execution on matching AppWorld task and repeat IDs. Relative improvement equals the difference in pass rates divided by the baseline pass rate. “Did not improve” includes ties.

| Method | Related challenge | Accuracy vs direct baseline ↑ | Extra model calls ↓ |
| --- | --- | --- | --- |
| Target Ledger | Writes affect unintended IDs | Improved by 8.6% | None required |
| Frozen lesson retrieval | Recurring mistakes | Improved by 8.4% | Development |
| Complete collection coverage | Mutating a collection skips later pages | Improved by 6.1% | None required |
| Completion gate | Premature submission | Improved by 5.0% | None required |
| Timeouts and bounded backoff | Interrupted rollouts | Improved by 3.6% | Some |
| Short checkpoint | Unchecked first write or submission | Improved by 3.1% | Some |
| Evidence-backed state verification | Unverified outcomes | Improved by 2.7% | None required |
| State acknowledgment | Missed side effects | Improved by 1.9% | None required |
| Partial-write recovery | Incomplete batches | Improved by 1.1% | None required |
| Plan-and-Solve | Missing subgoals | Did not improve | Some |
| Evidence-first planning | Plans assume unavailable APIs | Did not improve | Some |
| Dynamic action masking | Writes outside the declared plan | Did not improve | None required |
| Deterministic batch execution | Inconsistent write sequences | Did not improve | None required |
| Precondition checks | Unmet write prerequisites | Did not improve | None required |
| Post-write readback | Unobserved write failures | Did not improve | None required |
| Shallow environment search | Ambiguous next actions | Did not improve | Multiple |
| Adaptive inference budget | Uncertainty at consequential decisions | Did not improve | Some |

Coverage varies by experiment. Scores combine available screening and held-out matches. Several configurations include Target Ledger, so their scores measure the whole configuration. Action masking and precondition checks share a run. The timeout result includes retries against a single-attempt baseline. Adaptive inference uses first attempts and shallow search uses the fixed selector.

## Conclusion

**Selected approach**

Use Target Ledger as the starting point for further AppWorld experiments. After discovering an API and reading records, the agent registers the IDs it intends to change for that write route. The harness tracks pending IDs and blocks writes outside the registered set on supported routes.

**Why**

Target Ledger showed the largest observed relative accuracy gain and requires no separate model call. It can still enforce an incorrect selection if the agent misreads a filter. Check the source records and collection coverage when investigating those failures.

Accuracy alone cannot establish determinism. Compare how often all five repeats pass and how often successful repeats produce identical final database exports on the same tasks.
