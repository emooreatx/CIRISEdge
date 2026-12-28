# Drafts: the link-stream seal (CC 5.3.3.10, E1)

Kept here so they outlive the session that wrote them. Not part of Edge.

- `cirisverify/`: patches on CIRISAI/CIRISVerify, on top of the commit in
  `cirisverify/BASE` (tag v27.0.0). `ciris_crypto::transit::link_stream`, its
  known answers and their generator, the section in
  `docs/TRANSIT_HANDSHAKE_V2.md`. No version bump.
- `cirisconstitution/`: patches on CIRISAI/CIRISConstitution, on top of the
  commit in `cirisconstitution/BASE`. The normative text in CC 5.3.3.10. No
  changelog entry, register row or version change.

Apply with `git am <dir>/*.patch` on the base commit.
