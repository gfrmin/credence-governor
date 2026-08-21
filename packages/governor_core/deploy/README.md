# deploy

The `systemd --user` units that run the governor, and the retention pass
[`docs/RETENTION.md`](../../../docs/RETENTION.md) describes.

```
credence-governor.service          the daemon on :8787
credence-governor-rotate.service   oneshot: ground -> rotate -> compress -> prune (R-D16)
credence-governor-rotate.timer     weekly, Persistent=true
rotate-capture.sh                  what the rotate service runs
membrane.conf                      see docs/membrane-shadow.md
```

## Install — symlink, never `cp`

```bash
cd "$(git rev-parse --show-toplevel)"
uv tool install credence-governor-core     # puts the daemon at ~/.local/bin
ln -sfn "$PWD"/packages/governor_core/deploy/credence-governor.service        ~/.config/systemd/user/
ln -sfn "$PWD"/packages/governor_core/deploy/credence-governor-rotate.service ~/.config/systemd/user/
ln -sfn "$PWD"/packages/governor_core/deploy/credence-governor-rotate.timer   ~/.config/systemd/user/
ln -sfn "$PWD"/packages/governor_core/deploy/rotate-capture.sh                ~/.local/bin/credence-governor-rotate
systemctl --user daemon-reload
systemctl --user enable --now credence-governor.service credence-governor-rotate.timer
curl -s localhost:8787/ready               # {"status":"ready"} after the ~10-20s engine boot
```

A copied unit is a second copy free to drift, and it makes this repo a record of what once
ran rather than the thing that runs. This file and `README.md` previously documented `cp`;
that is what produced the state this install section now fixes — on the one machine running
the governor, all three units and the rotate script existed only as local copies, with the
repo's versions never consulted.

**The last `ln` is the one people miss.** `credence-governor-rotate.service` starts
`%h/.local/bin/credence-governor-rotate`, so that path must resolve into this directory.
It was a real file rather than a symlink until 2026-08-22 — byte-identical to
`rotate-capture.sh`, but nothing would have said so had it drifted. The script is filed
under the name in its own header rather than the name it is installed as.

`credence-governor.service` starts `%h/.local/bin/credence-governor-daemon` and that is
correct as-is: it really is a `uv tool` entrypoint from `packages/governor_core`, installed
rather than hand-written, so there is nothing here for it to point at.

After `uv tool upgrade credence-governor-core`, run
`systemctl --user restart credence-governor.service`.

## `loginctl enable-linger` has a trap

Linger is what makes these units survive logout and reboot, and you almost certainly want
it. Know the cost: **a service started under linger has a LOCKED gnome-keyring**, so
anything resolving a credential through `secret-tool` fails at boot while working perfectly
when you test it over ssh. Nothing here needs the keyring today. If that changes, put the
value in a gitignored env file the unit reads — do not work around it by editing the
installed copy, which is how a tracked unit silently becomes a fork.

## Local overrides are deliberately absent

The deployment carries a drop-in this repo does not:
`credence-governor.service.d/capture.conf`, enabling raw-event capture with a high
`MAXLEN`. Its own first line says it is local-only and that the published default stays
off. It is excluded on purpose — do not "fix" the omission by committing it.
