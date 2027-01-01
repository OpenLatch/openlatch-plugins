# The authoring journey, step by step

## What each step returns

| Step | Tool and method | You get |
| ---- | --------------- | ------- |
| Limits | `drafts_read` `metadata` | The entries you can start from, the limits, whether speech is available, `custom_messages` (whether messages and test cases of the user's own are available); refused with `AI_NOT_ENABLED` when AI authoring is off |
| Brief | `drafts_write` `paste` | A `source` with its `id`: the text is kept as written |
| Draft | `drafts_write` `create` | A `public_id` and the `job_id` of the grounding job (`null` for a built-in preset: it arrives grounded, nothing to poll) |
| Read | `drafts_read` `get` | The draft: `revision`, `zone_ids`, `mode`, `preparation`, its intent policies with sentence, `message`, `capability`, `interview`, `cards`, `cases`, `confirmed`, and the `replay` |
| Read a large draft | `drafts_read` `get` with `params: {projection: "summary"}` | The same draft with every intent policy's `cases` empty, its `case_count` and its `case_messages` instead. Use it when `get` comes back in pages, as it often does for a framework preset: it is shorter, and gives each intent policy's `id` to answer and confirm it. It holds no test case: read without it to show the failing ones. `case_messages` holds the message of each test case that carries one: show them, and send each entry in the ratify's `messages` with `kind` `case`, alike ones included |
| Answer | `drafts_write` `answer` | The intent policy with the card answered. `body`: `card_key` and `choice` (`accept` or `change`, with `values`, `question` or `fallback` as the card asks) |
| Start the interview | `drafts_write` `start_interview` | The intent policy and the `job_id` that writes its first questions, or runs again the step that failed. `job_id` is `null` when there is nothing to start |
| Answer the interview | `drafts_write` `answer_interview` | The intent policy, and the next round's `job_id` once no question is open. `body`: `revision` (the interview's) and `answers`, each `{question_id}` with `choice` and `text` (the option's exact label), `choice` `other` and `text` (the user's words), `values` (the whole list) or `text`. All are saved, or none |
| Check an answer | `drafts_write` `check_answer` | `checks`, each `{value, status, message}` with `status` `pass`, `warn` or `fail`. `body`: `question_id` and `values` or `text`. Nothing is saved |
| Finish the interview | `drafts_write` `finish_interview` | The intent policy and a `job_id`. `body`: `revision`, and `enough` true with the exact `sentence` (its rules and test cases are written), or `enough` false, with what was `missed` when the user says it, at most 400 characters (another round) |
| Confirm | `drafts_write` `patch_policy` | The intent policy with `confirmed`. Its `body` may also change the `sentence`, the `dimension` or, on an Optimize intent policy, the `steer`; a changed sentence or steer is grounded again by a job |
| Message | `drafts_write` `patch_policy` | The intent policy with its `message`. `body`: `message` (`null` clears it) and the `revision` you read. The draft's revision moves; nothing is grounded again |
| Propose a test case | `drafts_write` `propose_case` | A `job_id`; the job's `result` is `{body, summary}`. `body`: `description`, the action in the user's words. Nothing is written to the draft |
| Add a test case | `drafts_write` `add_case` | The intent policy with the case (`origin: authored`) and the `job_id` that runs it. `body`: the draft's `revision`, the proposed `body`, `expect` (`allow`, `ask` or `block`), and optionally `description` and `message` |
| Zones | `drafts_write` `set_zones` | The draft with its `zone_ids` and `mode` |
| Prepare | `drafts_write` `prepare` | A `job_id`. `body`: the `revision` you read |
| Replay | `drafts_write` `replay` | A `job_id`: replays the draft against recorded actions, newest first, for at most 15 seconds. `body` `cursor`: the replay's `next_cursor`, to replay the next, older slice |
| Ratify | `policies_ratify` `draft` | The ratified policy, or a refusal below |

A draft over several pages repeats its own fields on each one, with `intent_policies_total`. In a summary, a row with
`continued` holds more `case_messages` of the intent policy with the same `id`: send those too. In a full read, each
intent policy comes with all its `cases`, unless it is too large for a page alone: it then carries `cases_from`, the
position of the first case given, and `case_count`, how many there are in all, and its `continued` rows hold the next
ones. The `index` of a test case to change or remove is then `cases_from` plus its position in the row. Every page
carries the draft's `revision`. When it differs from the page before, the draft changed: read it again from the first page. A ratify
with an older `revision` is refused with `DRAFT_NOT_PREPARED`.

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
| `RATIFY_MESSAGES_REQUIRED` | An intent policy or a test case carries a message and the ratify named none | Read the draft, show each message beside its sentence, send them in `messages` |
| `RATIFY_MESSAGES_MISMATCH` | The messages are not the ones this call puts in force | Read the draft again, show the user its messages now, and send exactly those |
| `CUSTOM_MESSAGES_UNAVAILABLE` | Messages and test cases of the user's own are not available on this site | Tell the user; author the policy without them |
| `MESSAGE_TOO_LONG` · `MESSAGE_CONTAINS_SECRET` · `MESSAGE_NOT_ALLOWED` | The text is over its limit, holds something that looks like a secret, or has no rule to carry it | Tell the user which, and ask for another text |
| `CASE_BODY_INVALID` | The body of the test case is not one the checks can run | Fix the field the details name, or start from `propose_case` |
| `AUTHORED_CASE_LIMIT` | The intent policy holds all the test cases of the user's own it can | Tell the user |
| `CASE_PROPOSAL_RATE_LIMITED` | Too many proposals this hour | Wait the seconds `retry_after` names; do not loop |
| `INTERVIEW_ANSWER_INVALID` | An answer fails the check of its question, or the `text` beside a `choice` is not the option's label; nothing was saved | Show the user what `details` says, ask for another answer, send the call again |
| `INTERVIEW_STEP_INVALID` | The interview does not take this call in its current `state` | Read the draft and make the call its `state` takes. In `message`, that is `patch_policy` with `message`: the user's wording, or `null` for none |
| `INTERVIEW_NOT_FINISHED` | The intent policy is confirmed before its interview is finished, or while `cases_pending` is true | Finish the interview, or wait for the test cases, then confirm it |
| `INTERVIEW_RATE_LIMITED` | Too many rounds of questions this hour; the answers are saved | Wait the seconds `retry_after` names, then send the same call with a new `idempotency_key`; do not loop |
| `DRAFT_NOT_PREPARED` | The draft was not prepared at this revision | `drafts_write` `prepare`, poll the job, then ratify |
| `DRAFT_REVISION_STALE` | The draft changed since the revision you sent (the interview, on its own calls); on a discard, it was discarded and opened again since you read it, and the newer draft stays | Read it again, show the user what changed, and use the new `revision` (on a discard, the new `opened_at`) |
| `EDIT_DRAFT_STALE` | The ratified policy changed since the edit draft opened | Read the policy again; open a new edit draft if the user still wants the change |
| `NO_ZONE` | The draft names no zone, or the policy to edit is in no zone | Choose a zone for a new draft; a policy in no zone cannot be edited |
| `AI_NOT_ENABLED` | AI authoring is off for the organization | Start from a built-in preset instead; an existing policy can still be edited (`edit`), without changing a sentence |
| `PREPARATION_TIMED_OUT` | The `error.code` of a `prepare` job that ran too long | Tell the user; do not retry in a loop |
| `FORBIDDEN` | The user's role does not allow authoring | Say which role is needed and ask an organization admin |
| `JOB_ALREADY_EXISTS` | A job of this kind is running for the draft | Poll it with `drafts_read` `job` |

A `propose_case` job that ends `failed` with `CASE_PROPOSAL_FAILED` found no agent action in the description: ask the
user to say what the agent does. A `prepare` job that ends `failed` carries an `error.code`. A retryable error is retried once with a new `prepare`;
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
