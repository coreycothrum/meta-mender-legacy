# meta-mender-legacy
Yocto/OpenEmbedded layer for maintaining **legacy versions of [`mender-client`](https://github.com/mendersoftware/meta-mender/tree/master/meta-mender-core/recipes-mender/mender-client)**.

This layer is intended for projects that must stay on older Mender client releases for
compatibility reasons while still integrating cleanly with a modern Yocto build setup.

## Purpose
- Provide recipes and metadata for older `mender-client` versions.
- Keep legacy client integrations separate from primary `meta-mender` development.
- Make it easy to pin client versions for long-lived products.

## Layer dependencies
This layer is expected to be used together with the standard Mender layers and core
Yocto/OpenEmbedded layers (for example `poky` and `meta-openembedded`).

At minimum, ensure your build includes the base Mender integration layer appropriate for
your release, plus this layer.

## Adding the layer
From your build environment:

```bash
bitbake-layers add-layer ../meta-mender-legacy
```

Or add it directly to `conf/bblayers.conf`:

```conf
BBLAYERS += "${TOPDIR}/../meta-mender-legacy"
```

## Selecting a legacy mender-client version
Pin the desired version in your `conf/local.conf` or distro configuration:

```conf
PREFERRED_VERSION_mender-client = "<legacy-version>"
```

If the recipe uses a versioned recipe filename, set the exact version provided by this
layer.

## Priority and overrides
If your build includes multiple layers that provide `mender-client`, make sure this layer
has sufficient priority to select the legacy recipe you intend to build.

Example:

```conf
BBFILE_PRIORITY_meta-mender-legacy = "8"
```

Adjust as needed for your layer stack.

## Compatibility notes
- Legacy client versions may not support newer server or artifact features.
- Validate update flows end-to-end before production use.
- Security fixes may not be available for very old client releases.

## Release Schedule and Roadmap
This layer will remain compatible with the latest [YOCTO LTS](https://wiki.yoctoproject.org/wiki/Releases). This mirrors what [meta-mender](https://github.com/mendersoftware/meta-mender) does.
