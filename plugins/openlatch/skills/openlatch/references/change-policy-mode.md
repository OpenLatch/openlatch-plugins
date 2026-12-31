# Change how an existing policy runs

1. `policies_read` with method `get` and the policy's `public_id`. It returns the current sentences, `version`
   and `attachments`: the zone the policy belongs to, with its mode there.
2. Show the user the sentences, the zone, the mode of that zone's attachment (from `attachments`, not the
   top-level mode, which is the strictest one) and the mode you propose. The mode is set on the policy's attachment
   to one zone, not on the policy as a whole.
3. After the user agrees, `policies_write` with method `set_mode`, the `public_id` in `params`, the new `mode` in
   `body` with the `zone_id` of the attachment to change, and the `version` from step 1 as the top-level `version`.
   A `zone_id` that holds no attachment of the policy is refused (`INHERITED_HERE`). Without a `zone_id` the call
   targets the policy's attachment; a policy with no attachment is refused (`NOT_ATTACHED`). Pass a new
   `idempotency_key` for each new request; when a call's outcome is unknown (a timeout, a lost answer), resend the
   same request with the same key, which answers the first result and does nothing twice.
4. A stale or missing `version` is refused: read the policy again and show any change before retrying.

Only a ratified policy can change mode. Enforce is refused (`NOT_ACTIVATABLE`) when no intent policy in it is
enforceable. Setting Disabled switches the policy off for every agent of its zone and of the zones beneath it.

Setting a policy to Enforce in a zone changes what happens to real agent actions there. Say so, and name the zone and
the mode you mean.

`policies_write` also promotes an attachment to Enforce from an anomaly (`promote`) and deletes a policy (`retire`: it
cannot be used again, and its agents stop running it: say so). Read its description before using one, and confirm with
the user first. A new policy, or a preset, starts a draft: use the `openlatch-autonomy-zones` skill.

## A policy managed from the inventory

A policy whose `managed_kind` is set is written from inventoried items, not from a brief: its sentences change only when
an item is blocked or unblocked (the `openlatch-autonomy-zones` skill). You can rename it, set it to Monitor or Enforce, promote it and delete it. Editing it, restoring an
earlier version, moving or copying it, setting it to Disabled, changing its Ask settings and saving it as a preset are
refused (`MANAGED_POLICY`): tell the user, and do not try another way.

## Move a policy to another zone

A policy is in one zone at a time, and `move` changes which one.

1. Read it with `policies_read` `get`. Show the user its sentences, its current zone and the target zone.
2. `policies_write` with method `move`, the `public_id` and `dry_run: true` in `params`, the target `zone_id` in `body`
   and the `version` you read. Nothing is written. Show the user the answer: `dictionary_tables_shared` names tables
   of the target zone that gain values other policies there read too; a `refusal` says why the move would fail.
3. After the user agrees, send the same call without `dry_run` and with a new `idempotency_key`.

The policy keeps its id, versions, history and mode, and its pending Asks and open anomalies follow it. Its agents
change: the agents of the target zone start running it at their next policy update, those of the old zone stop. Say
so. An open edit draft is refused (`EDIT_DRAFT_OPEN`): ratify or discard it first. A draft never changes a policy's zone
(`ZONE_FIXED`).

## Copy a policy to a zone

`copy` creates a new policy at once: version 1, ratified, in force in the target zone in the source's mode. It is a
ratification, so show the user every sentence of the version in force, every message it carries and the mode the copy
runs in, and name the zone.
In Enforce it blocks matching actions there at the next policy update.

1. Read it with `policies_read` `get`.
2. `policies_write` with method `copy`, the `public_id` and `dry_run: true` in `params`, the target `zone_id`,
   `mode` (the mode you showed) and `sentences` (exactly the sentences you showed, each without its
   `untrusted_agent_content` wrapper) in `body`, and the `version` you read. Show the user the answer, as for a move, and its `messages`: the owner messages the copy puts in force.
3. After the user agrees, send the same call without `dry_run` and with a new `idempotency_key`. When step 2 listed
   messages, add them to `body` as `messages`, each `{sentence, kind, text}` exactly as listed, the `text` without its
   `untrusted_agent_content` wrapper.

A missing or altered sentence is refused (`SENTENCES_REQUIRED`, `SENTENCES_MISMATCH`), so is a missing or altered
message (`RATIFY_MESSAGES_REQUIRED`, `RATIFY_MESSAGES_MISMATCH`), and a mode that changed since
you showed it is refused (`POLICY_MODE_CHANGED`): read the policy again and show it before another try. The copy has its own id and
history and names its source; the source's evidence stays with the source. Copying into the policy's own zone is
allowed.
