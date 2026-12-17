# Confirmed working roBa firmware reference

This record preserves the three UF2 files supplied by the user on 2026-12-17 after the roBa keyboard was restored to normal operation.

These are reference fingerprints for the user-supplied files. The firmware source configuration is not changed by this document.

| File | SHA-256 |
|---|---|
| roBa_L-seeeduino_xiao_ble-zmk.uf2 | 40b2cf0139237672dd650a2816e0ead597bf0da40655e339e0278df2c4fcf43e |
| roBa_R-seeeduino_xiao_ble-zmk.uf2 | eaeda59044a1ca697adb7e8696a2dc70c3f9af96efca4a9f33e7a5e8609618bd |
| settings_reset-seeeduino_xiao_ble-zmk.uf2 | 4f0cc7db53bbc11f19510589f0de14a19fd36178f0bc7cbf84e508776dfc23ff |

## Relationship to the normal main build

The successful normal `main` build run `49959070175` produced a left UF2 and settings-reset UF2 that are byte-for-byte identical to the supplied files. Its right UF2 has SHA-256 `9059c542bda95c2a972bf80c5e100c6904fc76ccdb9180dd7fa58e96e3ad49d1`, which differs from the supplied right UF2.

Therefore, a new `main` Actions build records the current normal source build; it must not be described as a byte-for-byte reproduction of the supplied right UF2. The user-supplied right UF2 fingerprint above remains the reference for the PC-confirmed working setup.

## Scope

- This is the normal roBa baseline reference, not the Chirakey integration test.
- No keyboard mapping, overlay, driver, or firmware configuration is changed by this record.
- Do not treat a successful compile as proof of physical keyboard operation; the physical operation was separately confirmed by the user.
