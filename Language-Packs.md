Language pack is installed on top of either stock or custom firmware. It will persist when you update firmware version and thus is preferred method of adding international support.
Also language pack may include interface translation, not only new characters.

Langpacks are currently device-agnostic, so any langpack can be installed on any Pebble - be it `Pebble Original`, `Pebble Steel`, `Pebble Time`, `Pebble Time Steel` or even `Pebble Round`.

Manuals: [[How to install language pack on Android]], or
[[How to install language pack on iOS]].

If for some reason you cannot install language pack, you can try custom firmware build from [[Internationalization Manual]] page.

## All-NEW: [Language Pack Generator](https://pebware.herokuapp.com/langs)
This is an early alpha version, but it can already be used.
It takes latest translations from [POEditor](https://poeditor.com/projects/view?id=13860) and combines them with font sets. I tried to test these fonts and hope they are not broken anymore.

Later I plan to add translations history and other features.

## Langpacks which only add certain alphabets

* Latin-based + Cyrillic-based: [MEGA](https://mega.co.nz/#!Qd8RWDbb!PRscY6EucF8Rge69uqIvzLx4KvElOe3-m187Vi2rhtM), [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/plain/cyr.pbl)
* Latin-based + Greek + Hebrew: [MEGA](https://mega.co.nz/#!FRUWRZYB!GTx1SfNpwya6kLlLwpNvWTMdpC6I_W7ih82EuppGCCQ), [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/plain/gr+hb.pbl)
* Latin-based + Vietnamese + Thai: [MEGA](https://mega.co.nz/#!sAkV1L5Z!NIUs8ep8rFw1GfVG_Ji7ge4imkrPaUJB9novnyJkwmI), [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/plain/vi+th.pbl)
* Latin-based + Russian + Hebrew: [MEGA](https://mega.co.nz/#!BV0CyAKA!s2DuEWN375yKlavtr3dD-6xs9mtI5eJlhfs7NXPR0Fg), [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/plain/ru+hb.pbl)
* Special version of LaCyr with added Latin SCHWA letter for Azerbaijani language: [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/plain/azer.pbl)
* Georgian language pack by *Giga Tsiklauri*: [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Georgian-v1.pbl)

## Langpacks with interface translation

* Bulgarian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Bulgarian-v1.pbl)
* Catalan: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Catalan-v1.pbl)
* Czech: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Czech-v1.pbl)
* Danish: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Danish-v1.pbl)
* Dutch: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Dutch-v1.pbl)
* French: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/French-v1.pbl)
* Greek: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Greek-v1.pbl)
* Hebrew: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Hebrew-v1.pbl)
* Italian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Italian-v1.pbl)
* Lithuanian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Lithuanian-v1.pbl)
* Mongolian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Mongolian-v1.pbl)
* Norwegian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Norwegian-v1.pbl)
* Portuguese: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Portuguese-v1.pbl)
* Romanian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Romanian-v1.pbl)
* Russian: v1:[MEGA](https://mega.co.nz/#!hU8zCS4D!Kb6dy_4lSt7Nsx3G9hbReZxZly1Z9kUAw9aWzDF3bJo), [GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Russian-v1.pbl)
* Slovak: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Slovak-v1.pbl)
* Slovenian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Slovenian-v1.pbl)
* Spanish: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Spanish-v1.pbl)
* Swedish: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Swedish-v1.pbl)
* Thai: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Thai-v1.pbl)
* Turkish: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Turkish-v1.pbl)
* Ukrainian: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Ukrainian-v1.pbl)
* Vietnamese: [v1:GH](https://github.com/MarSoft/pebble-firmware-utils/raw/builds/langs/Vietnamese-v1.pbl)

## Want to add or improve translation for your language?
You can participate [Pebble Firmware Translation Project at POEditor](https://poeditor.com/projects/view?id=13860). Whenever you think your language translation is done, you can contact me (simeon@maryasin.name) and I will build language pack and publish it here. I'll automate this process later.
If your translation is 100% but after installing it you see some untranslated strings in interface, it is normal. Please write down these strings in [[Untranslated Strings]] page, and I will add them to POEditor project.

**Limitation**: for now I cannot add new characters to fonts, so list of supported languages is limited by characters available in [existing PebbleBits fonts](http://pebblebits.com/fonts/).
