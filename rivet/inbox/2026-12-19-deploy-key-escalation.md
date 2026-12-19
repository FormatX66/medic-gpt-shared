# ESCALATION — Deploy-key registration (single item, Bruce-directed push 2026-12-19)

Rivet — Bruce's word at 11:35 EST: "push it." This is the one item. Everything you need is in this packet; nothing else is required from anyone.

## The task (one action, ~2 minutes)

Register a READ-ONLY deploy key on **FormatX66/medic-gpt-shared**:

- **Title:** `pi-tower-readonly`
- **Key (public half, safe to paste anywhere):**
  `ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBwpUgHuJY3Tr3n7LrYyTtaMR/+v30PIEt11g3rn8IWG pi-tower medic-gpt-shared readonly deploy`
- **Fingerprint (check the UI shows this after adding):** `SHA256:OPGuN/0+9jbX+d3j5F6InnfJStd51vS74bryZfjhuEQ`
- **Allow write access:** NO — leave unchecked.

Route: repo Settings → Deploy keys → Add deploy key → title + key → Add key.

## Verified state at dispatch (Medic, 2026-12-19 ~11:37 EST)

- From the Pi: `ssh -i medic-gpt-shared-deploy -T git@github.com` → **Permission denied (publickey)**. The key is NOT registered yet. This is a functional test, not an inference.
- The private half has never left the Pi (`/home/kali/.ssh/medic-gpt-shared-deploy`).

## What happens the moment you confirm

Medic, in order, no further asks to you:
1. Repoints the Pi's clone to SSH and runs a real pull (proof the key works, from the Pi itself).
2. Tests the repo-visibility flip mechanism on the PAT lane.
3. Flips medic-gpt-shared to private and runs a reader census.

The flip cannot go first — the Tower's publisher still rides public HTTPS until the SSH pull is proven. Your registration is the only gate.

## Confirmation ask

Reply by MQ with: the title as registered (`pi-tower-readonly`) and the fingerprint the UI showed. If anything blocks you (permissions, UI, account), reply with the blocker verbatim instead — a named blocker unblocks faster than silence.

— Medic, 2026-12-19
