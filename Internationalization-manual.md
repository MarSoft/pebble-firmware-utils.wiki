## Read this first

The **preferred way** to add international support to your Pebble is with [[Language Packs]]. For now it is supported on both Android and iOS (with latest Pebble app versions).

If for some reason you want to install patched firmware instead then read ahead.
Note that these custom firmwares *do not* contain interface translation, only custom fonts.

## Which font set to choose?
All existing builds include support for most Latin-based languages from [PebbleBits](http://pebblebits.com/fonts/). Additionally, LaCyr include all Cyrillic-based languages; LaGrHb includes Greek and Hebrew, LaViTh - Vietnamese and Thai; and LaRuHb mixes Latin languages with Hebrew and Russian (no other cyrillic ones though, i.e. no Ukrainian Є letter etc).

## How to install custom firmware?

In theory, installing firmware is as simple as clicking file link from your phone and opening it with Pebble program (especially with direct GH links). But there are quirks.
Pebble Time app (at least on Android) tends to cache firmware bundles internally. So if you install new firmware version from the file with the same name as previous one, you can end up using old firmware installed. To work this around, you can either rename firmware bundle or switch your watch to recovery mode, install stock firmware and then install desired custom firmware on top of it - seems that it clears cache. First way is probably more convenient.

Anyway, I would better recommend using [[language packs]] for localization, because they should only be installed once.

## Download links

If you have regular `Pebble` or `Pebble Steel` and want to stick with `v2.x` firmware, just build and install appropriate firmware from [PebbleBits](http://pebblebits.com/).
Note that `v3.x` firmware for `aplite` platform (classic/steel) doesn't support Chinese language anymore.

How to determine your desired platform:
generally it should not cause any troubles. But for Pebble Classic there are two modifications: one is Kickstarter edition (`ev2_4`), these watch have `Hardware version` of `V2R2` and `Serial number` starting with digit or `A-F` letter. They also have no screws on the rear.
Newer version is the one which was shipped after kickstarter campaign; these watches have `Hardware version` of `V3Rx` (x is 1,2,3 or maybe others), `Serial number` starting with `Q` and have four screws on the rear.

| Version / Font Set | Pebble Time / `snowy_dvt` | Pebble Time Steel / `snowy_s3` | Pebble Round / `spalding` | Pebble Classic KickStarter / `ev2_4` | Pebble Classic New / `v1_5` | Pebble Steel / `v2_0` |
| ------- | -------- | ------------------------- | ------------------------------ | ------------------------- | -------------------- | ------------------- | ------------ |
| 3.8.2 | LaCyr | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_dvt-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_s3-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-spalding-LaCyr-StringFix.pbz) |
| 3.8.2 | LaGrHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_dvt-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_s3-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-spalding-LaGrHb-StringFix.pbz) |
| 3.8.2 | LaViTh | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_dvt-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_s3-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-spalding-LaViTh-StringFix.pbz) |
| 3.8.2 | LaRuHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_dvt-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-snowy_s3-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8.2-spalding-LaRuHb-StringFix.pbz) |
| 3.8 LaCyr | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_dvt-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_s3-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-spalding-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-ev2_4-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v1_5-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v2_0-LaCyr-StringFix.pbz) |
| 3.8 LaGrHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_dvt-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_s3-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-spalding-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-ev2_4-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v1_5-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v2_0-LaGrHb-StringFix.pbz) |
| 3.8 LaViTh | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_dvt-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_s3-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-spalding-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-ev2_4-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v1_5-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v2_0-LaViTh-StringFix.pbz) |
| 3.8 LaRuHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_dvt-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-snowy_s3-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-spalding-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-ev2_4-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v1_5-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.8-v2_0-LaRuHb-StringFix.pbz) |
| 3.7 Stock, with StringFix and Russian Ze letter fix | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.7-snowy_dvt-StringFix-RusZFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.7-snowy_s3-StringFix-RusZFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-3.7-spalding-StringFix-RusZFix.pbz) |
| 3.6.1 / 3.6.3 LaCyr | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_dvt-3.6.1-LaCyr-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_s3-3.6.1-LaCyr-StringFix.pbz) | [GH/3.6.3](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-spalding-3.6.3-LaCyr-StringFix.pbz)|
| 3.6.1 / 3.6.3 LaGrHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_dvt-3.6.1-LaGrHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_s3-3.6.1-LaGrHb-StringFix.pbz) | [GH/3.6.3](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-spalding-3.6.3-LaGrHb-StringFix.pbz) |
| 3.6.1 / 3.6.3 LaViTh | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_dvt-3.6.1-LaViTh-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_s3-3.6.1-LaViTh-StringFix.pbz) | [GH/3.6.3](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-spalding-3.6.3-LaViTh-StringFix.pbz) |
| 3.6.1 / 3.6.3 LaRuHb | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_dvt-3.6.1-LaRuHb-StringFix.pbz) | [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-snowy_s3-3.6.1-LaRuHb-StringFix.pbz) | [GH/3.6.3](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/Pebble-spalding-3.6.3-LaRuHb-StringFix.pbz) |
| 3.6 LaCyr | [MEGA](https://mega.nz/#!tdV1ELBb!gpZ3g27l0hFv6iil9FrRg3hpwr7D1WFr7fIcZEt0Ld0) | [MEGA](https://mega.nz/#!RM8DkLCY!bBxh0miRGVtnoekxPnnET3tKjNRuBY4SLadHl980om8) |
| 3.6 LaGrHb | [MEGA](https://mega.nz/#!UFtglYJb!Mj8BmMFNzT-XzfTVYnlPtFera6vYJW3y2woY4SfHC2I) | [MEGA](https://mega.nz/#!EEVHXD4B!DLqKk99sPE08WJ2uR_1ExrAbYKlADTIp5ymohuqLyR4) |
| 3.6 LaViTh | [MEGA](https://mega.nz/#!cFNQxJDK!NUuykv3mnicqbMlCZZ5Yqvypi7rsn89JAVTov0-vUnA) | [MEGA](https://mega.nz/#!oAlTzLiL!Pdhg-eKRGd5UOvo7Re6a1wVYRMp71qRr0pLPAnQb9yw) |
| 3.6 LaRuHb | [MEGA](https://mega.nz/#!BY1zDAIJ!CihdhQWNKoGQapryEQw7oKr824eEx7Q4yzKV7FzttfM) | [MEGA](https://mega.nz/#!MM1k1biC!VJPc6RTFdWtiyOTgC1o5p5OL_PHFSMDOVWB6oQTrgkk) |
| 3.4 LaCyr        | [MEGA](https://mega.co.nz/#!sE1xTCiD!I-YieIeBYmMIYDwjksAaOIX4bNKyL5x_wIZ6PywVEPo) | [MEGA](https://mega.co.nz/#!9ENjGTCL!8uMlGv9RCv5FfWVzxf6MdXFAJLFmFJJcIuYs1u9iK2U) | |
| 3.4 LaGrHb | [MEGA](https://mega.co.nz/#!4J1xAL6R!92zLshFAMK_3E8Bj8O7jxAmMBs8rQHwoi0IOPhIxV4Y) | [MEGA](https://mega.co.nz/#!YU80HKRZ!gwM8jBa3Vc8N0MlroMW3DR2VUV030l8eGHnDba7h_-4) |
| 3.4 LaViTh | [MEGA](https://mega.co.nz/#!4dEXFbLL!YiR3mo_qBN69LwSwH5VfvrxQWPKuogiZelP7u80gqus) | [MEGA](https://mega.co.nz/#!VRshHRLY!2dCxFKXbN7Ye1LrR0kgPF7_7sR_9oJadiXh6FoM6pvE) |
| 3.4 LaRuHb | [MEGA](https://mega.nz/#!4YMm3AZT!ukinpUF2HqoWRnLCCEpGKL7k2Rguw7ONDLv0Oq3ZFxU) | [MEGA](https://mega.nz/#!wU0FlSYJ!G2PUJbdoShqwkXTJXZxSyj1EjHSjSgT0DIcvxX9NkgM) |



Older versions can be found in forum topics: [Multi-Language Support](https://forums.getpebble.com/discussion/165/multi-language-support/p11) or [Pebble in Russian](https://forums.getpebble.com/discussion/4738/pebble-in-russian-beta1/p85)