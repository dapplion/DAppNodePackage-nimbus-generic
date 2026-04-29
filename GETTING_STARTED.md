# Getting started

## Networks supported

This package supports:
- Ethereum Mainnet
- Gnosis Chain
- Hoodi

## Client layout

Nimbus is packaged as two separate services:
- **beacon-chain**
- **validator**

Default images:
- **beacon-chain** → `statusim/nimbus-eth2`
- **validator** → `statusim/nimbus-validator-client`

For the **Gnosis** variant, use the Gnosis-maintained images instead:
- **beacon-chain** → `ghcr.io/gnosischain/gnosis-nimbus-eth2`
- **validator** → `ghcr.io/gnosischain/gnosis-nimbus-validator-client`

This is the expected layout for DAppNode multiclient support and is the recommended path for Gnosis as well.

## Gnosis notes

For Gnosis checkpoint sync you can use either:
- `https://checkpoint-sync-gnosis.dappnode.net`
- `https://checkpoint.gnosischain.com`

If migrating from an older Gnosis-specific Nimbus package, prefer this generic package path instead of the older single-service packaging model.
