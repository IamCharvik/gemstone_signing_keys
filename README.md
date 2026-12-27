# gemstone_signing_keys

Signing keys for **GARUDAOS** unofficial LineageOS 24.0 builds for
`gemstone` (Xiaomi SM6375 — Redmi Note 12 5G / POCO X5 5G).

> ## WARNING — PUBLIC REPOSITORY WITH PRIVATE KEYS
>
> Every `.pk8` file here is an **unencrypted private signing key**. They are
> published intentionally so the build server can `repo sync` without GitHub
> authentication.
>
> **Anyone can use these keys to sign APKs, APEXes or OTA packages that will be
> accepted as genuine by a build signed with them.** These builds therefore
> provide no cryptographic proof of origin, and a third party could produce a
> fake "GARUDAOS" update that installs over them.
>
> If you ever want real signing security, generate a fresh key set and keep it
> private (see the LineageOS signing docs), then rotate. Changing keys requires
> a clean flash.

## Generation

Generated on 2026-12-27 with the official LineageOS signing-key template in an
AOSP-style tree layout, without modifying the template scripts:

- `LineageOS/scripts` → `lineage-priv-template` @ `0a632a2e0136c52e973fd2163ac4e7de8ddaaad3`
- `LineageOS/android_development` → `tools/make_key` @ `lineage-24.0`
- `LineageOS/android_external_avb` → `avbtool.py` @ `lineage-24.0`

All keys are RSA, self-signed, valid for 10000 days, unencrypted PKCS#8
(`.pk8`) with matching X.509 certificates (`.x509.pem`).

## Contents

- `keys.mk` — LineageOS 24 key configuration: `PRODUCT_CERTIFICATE_OVERRIDES`,
  AVB key path, default dev certificate `testkey`. Picked up automatically by
  `vendor/lineage/config/common.mk` through
  `-include vendor/lineage-priv/keys/keys.mk`.
- `Android.bp` — generated `android_app_certificate` modules for all 80
  certificate override names.
- 9 base keys (RSA-2048): `bluetooth`, `cts_uicc_2021`, `media`, `networkstack`,
  `nfc`, `platform`, `sdk_sandbox`, `shared`, `testkey`.
- `releasekey.pk8` / `releasekey.x509.pem` — symlinks to `testkey.*` for
  upstream template compatibility.
- 80 per-APEX/APK certificate override keys (RSA-4096), one per name listed in
  `PRODUCT_CERTIFICATE_OVERRIDES`.
- AVB (RSA-4096): `avb.pk8`, `avb.x509.pem`, and `avb_custom_key.bin`
  (extracted from `avb.pk8` with `avbtool`).
- `keys.sh`, `make_key.sh`, `check_keys.py`, `requirements.txt`, `BUILD.bazel`
  — upstream template support files. Do not run `keys.sh` here; it expects a
  full Android tree and would generate new keys alongside the existing ones.

## Usage

`local_mf/local_manifest.xml` syncs this repository to
`vendor/lineage-priv/keys`:

```xml
<project name="gemstone_signing_keys"
         path="vendor/lineage-priv/keys"
         remote="gemstone_charvik"
         revision="main" />
```

Then build as usual (`breakfast gemstone user`, `mka bacon`). The keys are
applied automatically.

To verify that built APKs/APEXes are signed with keys from this directory:

```bash
pip install -r vendor/lineage-priv/keys/requirements.txt
vendor/lineage-priv/keys/check_keys.py $OUT
```

AVB signing is optional: set `WITH_AVB := true` in the device tree and flash
`avb_custom_key.bin` to the `avb_custom_key` partition on devices that support
it.

## Certificate fingerprints (SHA-256)

| Key | Fingerprint |
| --- | --- |
| bluetooth | `CB:8B:B7:E8:61:E6:E1:2C:2F:B8:A3:DB:7A:C9:AA:BD:E1:C1:80:77:07:32:6E:D6:13:D8:71:5F:34:F6:17:9C` |
| cts_uicc_2021 | `9D:27:7D:55:1E:21:F5:EA:05:3F:A1:BF:C1:FC:C9:1C:DD:4D:84:D1:5E:62:62:B4:23:C0:6A:4B:BC:2A:F5:1A` |
| media | `69:61:17:CC:05:93:42:6F:66:B3:7F:23:7C:B7:3A:E8:3A:FF:AC:03:BE:CE:AF:1B:34:66:94:BE:25:92:66:F4` |
| networkstack | `FD:5C:09:8E:0A:75:9F:B3:71:D4:12:D0:04:B4:00:11:71:62:87:2B:E3:61:91:53:D8:C0:71:F7:93:F8:D3:CC` |
| nfc | `4A:F8:CE:3F:A0:9C:D3:D1:18:CB:7F:7F:2C:B7:B8:5B:2D:65:A4:A0:7B:92:AA:31:53:DE:F1:41:21:E9:3B:A9` |
| platform | `78:FF:A0:E2:90:0B:CA:21:39:B9:E0:54:97:D9:5F:2B:FE:2A:37:36:C9:D2:5C:7B:01:86:60:49:86:FF:E2:9D` |
| sdk_sandbox | `1E:1F:EA:36:C0:DA:21:C3:A3:8B:A4:B1:2C:DF:C3:30:17:94:47:F8:89:E9:B0:B6:6E:9D:D7:62:95:F3:B8:4A` |
| shared | `B5:BA:2C:59:B8:3D:1D:7E:4E:F4:73:89:1A:9E:66:63:11:7E:72:1D:30:70:28:D1:06:0A:37:36:B1:16:34:39` |
| testkey (+ releasekey) | `B1:D6:74:8B:D9:7E:F1:77:70:01:32:97:3A:43:9B:D9:73:C4:4D:46:2A:43:0E:BA:06:1B:B7:F2:55:8C:D4:21` |
| avb | `7B:D4:5A:A6:8E:F5:12:5B:1A:D5:2D:9F:D1:AE:53:4B:58:00:18:C9:29:B6:C6:38:7F:5B:67:E3:86:1D:30:ED` |

Fingerprints for the 80 certificate-override keys are in their `.x509.pem`
files.

## Notes

- These are brand-new keys. The first build signed with them requires a clean
  flash from any ROM signed with a different key (including the previous
  GARUDAOS key set); OTA updates from other keys will not be accepted.
- `testkey` is the default dev certificate in the LineageOS 24 template;
  `releasekey.*` simply points to it.
