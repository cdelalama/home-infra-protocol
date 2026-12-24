## 2026-12-24 - DocKit 4.34.4 topic recovery and upgrade choice

The full adoption uses LLM-DocKit 465eb09deb03bb88741847ec3c31b827c0af41ea on
the project base dfb1af57de0d69b4d122238e8a587c424e1024bf. Verify the
[portable record](../../.dockit-version.json) in a fresh checkout with the
approved central `scripts/dockit-adoption.py --project PATH`.

Read [the procedure](../RESUMING_WORK.md) and [topic routes](RESUME.md).
Recover the details, older attempts, live constraints and uncertainty yourself.
Keep evidence in owner records when a topic leaves the handoff. Prepend new
HISTORY entries and preserve the earlier entries in order. Ask once about
a verified newer release, respecting prior approval or deferral.
The [owner exceptions](../../.dockit-preserve) retain project copies. Review
them before adopting changes to these paths.


The retained [project tests](../../scripts/test-validator.sh) request plain
text explicitly in the two Trace checks that read text. Interactive clients
can keep their own visual format. The existing project manifest, version
scripts and release process still apply.

This is tooling maintenance. Preserve product priorities, the existing
client trust settings, approval boundaries and historical evidence. Check
the actual client before claiming activation. No deployment or runtime
acceptance follows from this update.

# DocKit adoption - 2026-09-23

Source: LLM-DocKit 4.16.3, patch candidate based on revision 361b393; final provenance is in the fleet report.

Adopted DocKit 4.16.3 delivery controls, visible skipped checks and exact Opus 5.5 high review policy. Existing deployment and acceptance gates remain unchanged.

This is a selective release rollout. Historical full-template identity is retained;
project hooks, versioning scripts, local validator regressions and excluded sections
are preserved. Copying delivery helpers does not integrate a mutation command.
Each project must bind its real probes and entrypoint and retain recovery evidence.

Delivered files:
- `scripts/dockit-validate-session.sh`
- `scripts/dockit-delivery-check.sh`
- `scripts/dockit-delivery-record.sh`
- `scripts/dockit-delivery-lib.sh`
- `scripts/dockit-delivery-state.awk`
- `scripts/test-delivery.sh`
- `docs/DELIVERY_CONTRACT.md`

Managed sections: independent-review-policy and delivery-evidence.

Validation and independent review are recorded in the source fleet report:
`LLM-DocKit/docs/FLEET_ROLLOUT_2026-09-23.md`.

The upstream regression suite runs in the DocKit source repository, where its
control-plane fixtures exist. Existing adopter regression files are preserved.
