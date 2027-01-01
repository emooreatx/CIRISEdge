# Kept call streams: proposed Constitution text (draft)

This branch holds one patch for the Constitution. It is proposed text and is
not ratified. It writes down the five rulings the owner approved for keeping
a call's streams, so that the text can be read and changed before it goes to
the Constitution's own repository. Nothing here has been pushed there.

## The five rulings

1. A chunk's position in a stream's log is its epoch, then its sequence
   number: every sealed chunk is a leaf, sent or not, and the leaf is the
   SHA-256 of the whole chunk as sealed.
2. A call's stream has no terminator chunk and its seal is unchanged; the
   head signed at the epoch boundary records where the epoch ends.
3. A kept stream's epoch keys are wrapped to the publisher alone at first; a
   wider grant is the owner's own later act, never a default.
4. A room can forbid keeping and never require it: the policy member
   `stream_keeping` (`allowed` or `forbidden`, `allowed` where absent), read
   when a node joins a call and given to its host with the result of joining.
   A publisher asked to keep where it is forbidden refuses by name,
   `call_keeping_forbidden`, and publishes unkept.
5. A kept chunk is stored and opened exactly as the live chunk: the same
   bytes, the same key, the call's own opener.

## Proposed beyond the five rulings

Two paragraphs follow from the rulings and are proposed here for the first
time. They want the owner's eye as much as the rest.

- A stream kept from a later position K0 (CC 5.3.3.8): the publisher keeps K0
  and the roots of the perfect subtrees over the log's first K0 leaves, at
  most 64 hashes, so a reader recomputes each head's root.
- A store that falls behind (CC 5.3.3.7): the publisher stops keeping at the
  first chunk it did not hold, signs a head up to it, wraps no later epoch
  and tells its user. The call never waits for the store.

## What the patch changes

- `constitution/part_5_transport_substrate.md`: CC 5.1 (one sentence),
  CC 5.3.3.1 (one sentence on `last_flag`), CC 5.3.3.7 ("One chunk seal",
  "Where the two inputs come from", "Keeping a call", and three new
  paragraphs), CC 5.3.3.8 (three new paragraphs, the head table's `epoch`
  cell, Cadence).
- `constitution/part_8_appendices.md`: the open row "A chunk's position in a
  stream's log" states the rule and stays in the open table, since no
  reference implementation builds the log of an A/V stream.
- `formal/derivation/refusal_tokens_review.tsv` and
  `manifests/refusal_tokens.tsv`: the review row for `call_keeping_forbidden`
  and the regenerated manifest. The token check fails without them.

## How to apply

The patch applies on the base commit named in `cirisconstitution/BASE`
(v1.0-rc25, since 2027-01-01). It is
independent of the link-stream seal drafts (branch `drafts/link-stream-seal`):
neither needs the other.

    git checkout -b kept-call-streams "$(cat cirisconstitution/BASE)"
    git am cirisconstitution/0001-*.patch

Where it is applied beside other changes to Part 5, do not merge the hunk of
`manifests/refusal_tokens.tsv`: most of it is line references. Keep the one
new row of the review file and regenerate the manifest:

    python3 tools/build_refusal_tokens.py

## Checks run on the base commit with the patch

- `python3 -I tools/check_text_lints.py`: passes, every count as on the base.
- `python3 -I tools/build_refusal_tokens.py --check`: passes, 411 rows, one more than the base.
- `check_links`, `check_stale_refs`, `check_claims`, `claims_audit`,
  `check_rule_entries`, `family_text_coverage --check`,
  `recut_sections --evidence-rows --check`: pass.
- `check_restatements`: passes and reports 6 uncited where the maximum is 7.
  The maximum and the checks' worklists are not changed by the patch.

## Left for the Constitution's repository

- The claim `CLM-call-kept-by-publisher` (`constitution/claims.tsv`) and the
  calls card still point at a ticket number that its repository says is
  another item. The pointer is not changed here.
- A registry line for `stream_keeping` and its two values. The room record's
  `policy` map is open, so the CDDL admits the member as it stands.
- The Kernel's reading of `policy.stream_keeping` from the newest version of
  the room's record a node holds.
- A carrier for K0 and the subtree roots of a stream kept from a later
  position: the text says the publisher keeps them and names no row.
- The verifier's rule for a head's `epoch` at an epoch boundary.
- The changelog's list of open items still names a chunk's position.
- A node that cannot read the room's record. The text says what `forbidden`
  and an absent member mean, and nothing for a node whose store cannot say
  which it is. Edge as built keeps nothing then and starts the call all the
  same; it names the reason `call_keeping_room_unread` to its host, reads
  again as each epoch begins, and keeps from the host's next request once
  the store answers. Whether that is a rule of the text (a node that cannot
  read the member MUST NOT keep) is for the Constitution; the token is a
  host's reason, not a refusal on the wire.

- A node that stops in a call. The text says the producer signs a head at
  each epoch boundary, on a cadence and at sealing, and nothing for the
  units a stopped node left in its store past its last head. Edge as built
  signs a head over them when the node starts again, and that head does not
  seal the stream: the call seals and sends ahead of the store, so the node
  does not know what it sent after the last unit the store holds. Such a
  stream then has no sealing head for good, which says that its end is not
  known. Whether the text should say so, and whether a verifier may take a
  stream with no sealing head as ended once its publisher has left the
  call, is for the Constitution.

## Edge as built against this text

On the fork's `main` (fa7d8607) and `store-doors` (120c6e74):

- `RoomMembers::stream_keeping` is the read of the member. No store answers
  it yet, so a release node reads "cannot say"; and no store has doors for a
  kept stream yet, so a release node keeps nothing and says
  `call_keeping_no_store`.
- The host is told what the room says by an event of the call, when the
  call starts and when a reading differs.
- In tests the whole path runs over a store in memory: a stream kept
  through three epoch changes reads back as it was heard, the stored units
  are the units sent, and every head matches the stored units.
- A node with no keeper hashes nothing of what it sends, and a stream that
  began then is not kept later: its first units are in no log.
- After a stop, `close_unheaded` signs the head described above for each
  stream the store names (`KeptRead::unheaded`), and a reading says how
  many units no head covers (`ReadSummary::past_heads`).

## What a store's doors for kept streams have to offer

Edge's two seams, `KeptStore` and `KeptRead` in `src/call/keeper.rs`, are
the whole list. To write: a keeping's start (position and subtree roots),
an epoch (position of its unit 0, the binding, the key, wrapped to the
publisher alone), units in order and durable on return, the bytes of a head
for signing, and the signed head. To read: the keepings, the epochs with
their keys for whom they are wrapped to, units from a position, the heads,
and the streams with a unit no head covers.
