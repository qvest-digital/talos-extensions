# mxlfs extension

Kernel module of [mxlfs](https://github.com/danielclasen/mxlfs), a memory
filesystem for MXL domains.

## Source and licence

The module is GPL-2.0-only. `mxlfs-pkg` in
[qvest-digital/talos-pkgs](https://github.com/qvest-digital/talos-pkgs) builds
it from the release tarball of mxlfs; the fork
[qvest-digital/mxlfs](https://github.com/qvest-digital/mxlfs) keeps a copy of
its source. `vars.yaml` pins the package by digest. The fork workflows of both
repositories label each image they publish with the commit it was built from
(`org.opencontainers.image.revision`) and tag that commit with the image's
name.

## Installation

See [Installing Extensions](https://github.com/siderolabs/extensions#installing-extensions).

The module is built in the fork of siderolabs/pkgs, whose kernel build signs
it with a key the released Talos kernel does not hold. A node loads it only
when booted without `module.sig_enforce`.

## Usage

Load the module through the machine config:

```yaml
machine:
  kernel:
    modules:
      - name: mxlfs
```

and mount it where the MXL domain lives, for example `/run/mxl/domain`.
