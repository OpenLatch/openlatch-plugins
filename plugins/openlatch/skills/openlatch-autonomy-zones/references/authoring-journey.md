# The authoring journey, step by step

## What each step returns

| Step | Tool and method | You get |
| ---- | --------------- | ------- |
| Limits | `drafts_read` `metadata` | The entries you can start from, the limits, whether speech is available; refused with `AI_NOT_ENABLED` when AI authoring is off |
| Brief | `drafts_write` `paste` | A `source` with its `id`: the text is kept as written |
| Draft | `drafts_write` `create` | A `public_id` and the `job_id` of the grounding job (`null` for a built-in preset: it arrives grounded, nothing to poll) |
| Read | `drafts_read` `get` | The draft: `revision`, `zone_ids`, `mode`, `preparation`, its intent policies with sentence, `capability`, `cards`, `cases`, `confirmed`, and the `replay` |
| Read a large draft | `drafts_read` `get` with `params: {projection: "summary"}` | The same draft with every intent policy's `cases` empty and its `case_count` instead. Use it when `get` is refused as too large, as it often is for a framework preset: it gives each intent policy's `id` to answer and confirm it |
| Answer | `drafts_write` `answer` | The intent policy with the card answered. `body`: `card_key` and `choice` (`accept` or `change`, with `values`, `question` or `fallback` as the card asks) |
| Confirm | `drafts_write` `patch_policy` | The intent policy with `confirmed`. Its `body` may also change the `sentence` or the `dimension`; a changed sentence is grounded again by a job |
| Zones | `drafts_write` `set_zones` | The draft with its `zone_ids` and `mode` |
| Prepare | `drafts_write` `prepare` | A `job_id`. `body`: the `revision` you read |
| Replay | `drafts_write` `replay` | A `job_id`: replays the draft against recorded actions, newest first, for at most 15 seconds. `body` `cursor`: the replay's `next_cursor`, to replay the next, older slice |
| Ratify | `policies_ratify` `draft` | The ratified policy, or a refusal below |

Between `drafts_read` `job` polls, do not run a standalone foreground shell `sleep`: start a background wait
(`run_in_background: true`) or use the client's native wait/scheduler tool and poll again after its completion
notification arrives. Inside a foreground subagent, ending a turn kills background shell waits: use a native wait tool
there, or return the `job_id` to the parent session to poll. If background waits are unavailable or refused, tell the
user the job is still running and ask before polling again.

An intent policy whose `capability` is `refuse` cannot be enforced; its `refusal` says why. Show it to the user and
leave it out: it is not sent in `sentences`. Send only the confirmed, ratifiable sentences; an unconfirmed intent policy is left out too.

## Built-in preset keys

Pass one of these as `key` to `drafts_read` method `presets` to read that preset, and as `preset.key` to `drafts_write`
`create`. Framework presets are listed for organizations that have them.

| Key | Title |
| --- | ----- |
| `examples` | Examples |
| `atr` | Agent Threat Rules |
| `eu-ai-act` | EU AI Act |
| `ffiec` | FFIEC IT Handbook |
| `iosco` | IOSCO Supervisory Toolkit |
| `iso-42001` | ISO/IEC 42001:2023 |
| `mitre-atlas` | MITRE ATLAS |
| `nist-ai-600-1` | NIST AI 600-1 |
| `nist-sp-800-53` | NIST SP 800-53 Rev. 5 |
| `owasp-ml` | OWASP Machine Learning Security Top Ten |
| `owasp-agentic` | OWASP Top 10 for Agentic Applications |
| `owasp-llm` | OWASP Top 10 for LLM Applications |

## When a call is refused

| Code | Meaning | Do |
| ---- | ------- | -- |
| `SENTENCES_REQUIRED` | The ratify carried no sentences | Read the draft, show the sentences, send them |
| `SENTENCES_MISMATCH` | The sentences are not the ones this call puts in force | Read the draft again with `drafts_read` `get`, show the user what it holds now, and send exactly those |
| `DRAFT_NOT_PREPARED` | The draft was not prepared at this revision | `drafts_write` `prepare`, poll the job, then ratify |
| `DRAFT_REVISION_STALE` | The draft changed since the revision you sent; on a discard, it was discarded and opened again since you read it, and the newer draft stays | Read it again, show the user what changed, and use the new `revision` (on a discard, the new `opened_at`) |
| `EDIT_DRAFT_STALE` | The ratified policy changed since the edit draft opened | Read the policy again; open a new edit draft if the user still wants the change |
| `NO_ZONE` | The draft names no zone, or the policy to edit is in no zone | Choose a zone for a new draft; a policy in no zone cannot be edited |
| `AI_NOT_ENABLED` | AI authoring is off for the organization | Start from a built-in preset instead |
| `PREPARATION_TIMED_OUT` | The `error.code` of a `prepare` job that ran too long | Tell the user; do not retry in a loop |
| `FORBIDDEN` | The user's role does not allow authoring | Say which role is needed and ask an organization admin |
| `JOB_ALREADY_EXISTS` | A job of this kind is running for the draft | Poll it with `drafts_read` `job` |

A `prepare` job that ends `failed` carries an `error.code`. A retryable error is retried once with a new `prepare`;
anything else is reported to the user as it is.

## Reading the evidence for the user

- **Sentence and dimension.** Quote the sentence exactly, then say in your own words what it forbids or requires and
  which dimension it belongs to.
- **Test cases.** Each case is an action with the verdict the sentence should give: `should-block`, `should-allow`
  or `look-alike`. Show a few of each kind and name any that fail. A failing case means the sentence does not do what
  it says: offer `drafts_write` `fix` and, if the user agrees to the proposed change, `apply_fix`, or edit the
  sentence with `patch_policy`.
- **Replay.** It runs the draft over recorded actions. Report how many it would have caught, split by Allow, Ask
  and Block, and how many rows could not be read; an unreadable row is never a pass. A replay that is `empty` or
  `engine_unavailable` proves nothing: say so. The replay starts once the draft is prepared and never holds up the
  ratify: do not wait for it before ratifying unless the user asks. On a busy organization it covers only the newest
  actions: when `has_more` is true, say what it covered (`total` of `window_events` actions, from `covered_from` to
  `covered_to`), never "the last 48 hours", and offer `drafts_write` `replay` with `body` `cursor` set to
  `next_cursor` to replay older ones.
- **Mode.** In Monitor the policy records what it would have done; in Enforce it acts on real agent actions. Name the
  zone and the mode before asking for the ratify.

## After the ratify

Read the policy with `policies_read` method `get` and tell the user its `version` and the zone it belongs to. Changing
how it runs later is `policies_write`, described in the `openlatch` skill.
