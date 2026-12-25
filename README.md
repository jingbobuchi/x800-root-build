# x800-root-build

Cloud build helpers for the SM-X800 (gts8pwifi) macOS port.

`patch-boot-feike.yml` repacks the stock `X800ZCU2BVK5` `boot.img` with
[fei-ke/Magisk v28.0-mod](https://github.com/fei-ke/Magisk/releases/tag/v28.0-mod)
(upstream Magisk + a bind-mount that masks `/system/app/ActivationDevice_V2`,
needed because the China-region setup wizard fails TEE attestation with
`[2002]-45` once the device is rooted).
