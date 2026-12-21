# Amazon EC2 EFA network driver

## Source and licence

The module is GPL-2.0-only OR BSD-2-Clause. `efa-pkg` in
[qvest-digital/talos-pkgs](https://github.com/qvest-digital/talos-pkgs) builds
it from the [amzn-drivers](https://github.com/amzn/amzn-drivers) release with
the patch in `efa-pkg/patches`; `vars.yaml` pins the package by digest. The
fork workflows of both repositories label each image they publish with the
commit it was built from (`org.opencontainers.image.revision`) and tag that
commit with the image's name.

## Installation

See [Installing Extensions](https://github.com/siderolabs/extensions#installing-extensions).

## Usage

See [Amazon EFA driver](https://github.com/amzn/amzn-drivers/tree/master/kernel/linux/efa) documentation for more information.
The driver is already built and installed in this extension, so ignore the build instructions in the documentation.

The module is not autoloaded, so the machine configuration has to ask for it:

```yaml
machine:
  kernel:
    modules:
      - name: efa
```

The device appears as `/dev/infiniband/uverbs0` on an instance type that carries
an EFA interface. Instance types without one load the module and expose nothing.
