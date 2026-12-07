# VAR Downloader

داونلۆدەری تایبەتی تیمی **ڤار میدیا** — ڤیدیۆ، لایڤ، دەنگ و ژێرنووس لە فەیسبووک، یوتیوب، ئینستاگرام، تیکتۆک و X.

دیزاین و گەشەپێدان: **ڕێبین علی** — بۆ بەشی کریەتیڤی ڤار میدیا.

## دامەزراندن

لە بەشی [Releases](https://github.com/RebenIt/var-downloader/releases/latest) فایلی `VAR-Downloader-Setup-x.y.z.exe` دابگرە و دوو کلیکی لێ بکە.

- Windows 10 یان 11 (64-bit)
- پێویستی بە دەسەڵاتی ئەدمین نییە
- yt-dlp و ffmpeg لەناو ئەپەکەدان

ئەگەر SmartScreen پەیامی «Windows protected your PC» پیشان دا: **More info** ← **Run anyway**.

## نوێکردنەوەی خۆکار

ئەپەکە لە هەر کاتێکدا دەکرێتەوە، فایلی `latest.json` لە کۆتا Release دەخوێنێتەوە. ئەگەر وەشانێکی نوێتر هەبێت، ئەپەکە دادەخرێت تا نوێ دەکرێتەوە. Setup ـی نوێ دادەگرێت، SHA-256 پشکنین دەکات، و بە بێدەنگی دای دەمەزرێنێت.

## بڵاوکردنەوەی وەشانی نوێ

هەر Release ـێک دەبێت **دوو فایل**ی تێدا بێت:

1. `VAR-Downloader-Setup-x.y.z.exe`
2. `latest.json`

```json
{
  "version": "x.y.z",
  "file": "VAR-Downloader-Setup-x.y.z.exe",
  "sha256": "...",
  "mandatory": true,
  "notes": "..."
}
```

> ئەم repo ـە تەنها بۆ Release ـەکانە. کۆدی ئەپەکە لێرە نییە.
