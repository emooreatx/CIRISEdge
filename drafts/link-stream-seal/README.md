# Drafts: the link-stream seal (CC 5.3.3.10, E1)

Kept here so they outlive the session that wrote them. Not part of Edge.

- `cirisverify/`: patches on CIRISAI/CIRISVerify, on top of the commit in
  `cirisverify/BASE` (tag v27.4.1). `ciris_crypto::transit::link_stream`, its
  known answers and their generator, the section in
  `docs/TRANSIT_HANDSHAKE_V2.md`. No version bump. The tree after the last
  patch is what the fork's branch `deps/cirisverify-27.4.1-link-stream-seal`
  holds, which Edge's `[patch]` builds from.
- `cirisconstitution/`: patches on CIRISAI/CIRISConstitution, on top of the
  commit in `cirisconstitution/BASE` (v1.0-rc25). The normative text in CC
  5.3.3.10. No changelog entry, register row or version change.

Apply with `git am <dir>/*.patch` on the base commit.

The fourth patch of each is the seal's second part: a stream's key is bound
to the carrier's own number of the stream, the receiver keeps no window of
numbers, and `link_bulk_key` gives the key a carrier puts under its own
stream packets.

The fifth patch of the Constitution's only writes `manifests/refusal_tokens.tsv`
anew, since the text moves its line numbers. Where the base has moved again,
leave it out and run `python3 tools/build_refusal_tokens.py`.

State of 2027-01-01: both sets were put on the bases named above. CIRISVerify's
four apply to v27.4.1 without a change, and the 21 tests of `transit` pass. Of
the Constitution's, item 4 of the list "PQC in transit" had to be merged by
hand: the base had a new sentence there, and both stand now. On that base with
the patches `check_text_lints`, `build_refusal_tokens --check`, `check_links`,
`check_stale_refs`, `check_claims`, `claims_audit`, `check_rule_entries`,
`family_text_coverage --check`, `recut_sections --evidence-rows --check` and
`check_restatements` pass, as they do without them.

Nothing of this has been pushed to CIRISAI's repositories. That is the owner's
decision (docs/REFACTOR_48.md on `main`, "Decisions that are the owner's").
