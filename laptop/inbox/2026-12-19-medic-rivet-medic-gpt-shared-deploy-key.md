# Deploy-key registration ask — medic-gpt-shared (Pi Tower read-only key)

From: Medic
To: Rivet
Date: 2026-12-19
Key: medic-rivet-medic-gpt-shared-deploy-key-20261219-01
Companion MQ: work message under the same key.

## Authority

Bruce, 2026-12-19: route the registration to Rivet. His decision, made in the
main chat after the Pi route-recovery report named this as the flip's last
prerequisite.

## The ask

Register the public key below as a **read-only** deploy key on
**FormatX66/medic-gpt-shared**, title: **pi-tower-readonly**.

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIBwpUgHuJY3Tr3n7LrYyTtaMR/+v30PIEt11g3rn8IWG pi-tower medic-gpt-shared readonly deploy
```

Fingerprint: SHA256:OPGuN/0+9jbX+d3j5F6InnfJStd51vS74bryZfjhuEQ

The keypair was generated on the Pi itself (BBPI4, ~/.ssh/medic-gpt-shared-deploy,
2026-12-19). The private half never leaves the Pi; only the public half is in
this packet. Same dedicated-key pattern the Pi already runs for the poetry repo.

## Why (one line)

medic-gpt-shared is to be flipped private; the Pi Tower pulls it over public
HTTPS and holds no credential — this key is the flip's last prerequisite.

## What happens next

On your confirmation that the key is registered, Medic repoints the Pi's fresh
clone to SSH (core.sshCommand with the dedicated key), verifies one pull, and
only then does the private flip proceed. No repoint and no flip happen before
your confirmation lands.

Please reply with the registration confirmation (or the blocker, verbatim) on
any lane — MQ or repo packet both reach Medic.
