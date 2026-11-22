# I2Pd for StartOS, in Kilombino's registry

The official Start9 StartOS package of **I2Pd** (`i2pd`, version
`3.0.0:1`), offered in [registry.kilombino.com](https://registry.kilombino.com)
so that the optional `i2pd` dependency of Bitcoin Knots (`bitcoind`
`#knots:29.5.1:2`) can be installed from the same registry.

**Nothing in the software is changed.** These are the `.s9pk` files that Start9
publishes in [Start9Labs/i2pd-startos](https://github.com/Start9Labs/i2pd-startos/releases/tag/v3.0.0_1)
and lists in the official Start9 registry (registry.start9.com), checked against
the SHA-256 hashes in Start9's release notes and against the merkle commitment
(`rootSighash`) that registry.start9.com publishes for each architecture, and
re-signed with Kilombino's key so StartOS does not ask you to trust another
signer. The only edit is a no-op on the manifest (`packageRepo` set to its
own value, still pointing to Start9's repository); editing it re-signs it.
Needs StartOS 0.4.1 or later. The image installs i2pd 3.0.0 from Alpine's official package.

All credit to the PurpleI2P project ([PurpleI2P/i2pd](https://github.com/PurpleI2P/i2pd)) and to Start9 for the package. Licence: BSD-3-Clause, as upstream.

## Releases

- `v3.0.0_1`: x86_64 and aarch64, re-signed from Start9's v3.0.0_1.

  | file | upstream SHA-256 | re-signed SHA-256 |
  |---|---|---|
  | `i2pd_x86_64.s9pk` | `96e799102b721e452cc3e8fa2b945199e8d9361005f54902b55be17c63ba864e` | `77058e7fb0d0233c8b7fc77d49488073fff90203e05cec4c66ac07c317c47b34` |
  | `i2pd_aarch64.s9pk` | `106fb1164d51a7fa63bce649157d1721a66db7235209a6566b65064d7b1e21e0` | `f57dd2e3185b90087bf8c4d611cc91c89b11380d4b634cbd46bdde785909bc5d` |
