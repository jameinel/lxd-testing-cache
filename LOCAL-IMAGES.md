# Local LXD image note

In the default LXD project, `juju/ubuntu@22.04/amd64` points to a locally
upgraded Jammy container image built on 2026-12-10 from the official Ubuntu
20261109 image. Its additional alias is `juju-ubuntu-22.04-fresh-amd64`, and
its `label=fresh` property makes `images refresh` warn and skip it.

The customized image does not automatically track upstream. Rebuild it when
needed, or switch the Juju alias back to the official image. The official
image is retained as `ubuntu-22.04-upstream-amd64` with auto-update enabled.
Check the current upstream fingerprint before switching:

```sh
lxc query local:/1.0/images/aliases/ubuntu-22.04-upstream-amd64
lxc query -X PATCH local:/1.0/images/aliases/juju%2Fubuntu%4022.04%2Famd64 \
  -d '{"target":"<upstream fingerprint>"}'
```

The original upgrade held back `tmux`; it was available for upgrade in the
test container. Before publishing, the image was cleaned with
`cloud-init clean --logs --seed --machine-id` and its SSH host keys were
removed.
