# THIRD PARTY NOTICES

النصوص الكاملة في فولدر `licenses` جنب البرنامج.

| المكون | الإصدار | الترخيص | المصدر |
|---|---|---|---|
| libmpv (mpv وFFmpeg وlibplacebo وlibass ومكتبات مدمجة) | 0.42.0 | LGPLv3 | https://github.com/mpv-player/mpv/releases/tag/v0.42.0 |
| Bergamot translator (Mozilla) | 0.6.0 | MPL-2.0 | https://github.com/mozilla/translations |
| ملفات الترجمة من إنجليزي لعربي (Mozilla) | en-ar base-memory | MPL-2.0 | https://github.com/mozilla/translations |
| ملفات باقي لغات الترجمة (Mozilla)، بتتحمل وقت الحاجة ومش جوه البرنامج | الأحدث وقت التحميل | MPL-2.0 | https://github.com/mozilla/translations |
| Windows App SDK / WinUI 3 | 2.7.2 | Microsoft Software License Terms | nuget.org |
| .NET Runtime | 10.0 | MIT | https://github.com/dotnet/runtime |
| CommunityToolkit.Mvvm | 8.4.2 | MIT | nuget.org |
| Microsoft.Data.Sqlite | 10.0.16 | MIT | nuget.org |
| SQLitePCLRaw | 2.1.14 | Apache-2.0 | nuget.org |
| SQLite | مدمج | Public domain | https://sqlite.org |
| Serilog, Serilog.Sinks.File | 4.4.2, 8.0.0 | Apache-2.0 | nuget.org |

## Bergamot translator

الملفين `Assets\translate\bergamot-translator.js` و`.wasm` زي ما هما من Mozilla من غير تعديل، وكمان ملفات `Assets\translate\packs\en-ar` بعد فك الضغط بس. النص الكامل للرخصة في `licenses\MPL-2.0.txt`.

## libmpv

‏`libmpv-2.dll` ملف منفصل ومن غير أي تعديل، وتقدر تستبدله بنسخة متوافقة من عندك.

الأرشيف: `libmpv-v0.42.0-x86_64-w64-mingw32-lgpl.zip`
SHA-256: ‏`8e5f77430efc53ef175804ba6618527e3af0448a0dcabf04d3cc72659d1a6fce`

مبني بـ `-Dgpl=false`، وFFmpeg جواه LGPL version 3، ومن غير x264 ولا x265 ولا fdk-aac.

مكتبات مدمجة حسب إعدادات البناء: chromaprint, dav1d, fontconfig, freetype, fribidi, gmp, game-music-emu, harfbuzz, lcms2, libaom, libaribb24, libaribcaption, libbluray, libcurl, libiconv, libjxl, kvazaar, lcevc, LAME, openapv, opencore-amr, openh264, openjpeg, libopenmpt, Opus, rav1e, librist, librsvg, snappy, soxr, SRT, libssh, SVT-AV1, Theora, TwoLAME, uavs3d, VMAF, Vorbis, libvpl, libvpx, VVenC, libwebp, libxml2, zimg, ZeroMQ, zvbi, xz, OpenAL Soft, SDL2, zlib.

## لسه مفتوح

- [x] رابط السورس الرسمي لنفس إصدار mpv، والـ hash، وطريقة الاستبدال: هنا وفي صفحة الـ Release.
- [ ] إرفاق نص ترخيص كل مكتبة مدمجة جوه libmpv، واستضافة نسخة من السورس المطابق للبناء كله عندنا.
- [ ] مراجعة قانونية لشروط الاستخدام المكتوبة في `licenses/NABIVUE-TERMS.txt` (مطلوبة في بند 3 من رخصة Windows App SDK).
- [ ] رأي قانوني في براءات H.264 وHEVC وVVC وAC-3 وDTS.
