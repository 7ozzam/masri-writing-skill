# Transcripts, captions, and video copy

Use this guide when cleaning up speech-to-text transcripts (Whisper, `local-whisper-mcp`, or other ASR engines), writing subtitles (`.srt`), generating pre-transcription hints, scripting voiceovers, or drafting on-screen hooks and beat titles in Egyptian Arabic.

Apply the same discipline as app copy: keep meaning exact, match the speaker and viewer, and write natural Egyptian instead of stiff formal Arabic.

## Choose the video register

| Format | Tone and style |
|---|---|
| **App demos & tutorials** | Direct, clear everyday Egyptian. Match exact UI labels shown on screen («اضغط على Save» or «اضغط على حفظ»). One step per sentence, short breath-length lines. |
| **Podcasts & interviews** | Preserve conversational rhythm, speaker turns, and natural particles («بص»، «يعني»، «طب»، «أصل»، «بالظبط»). Keep banter and reactions intact. |
| **Shorts, Reels & TikTok** | Fast, spoken, zero formal throat-clearing. Short punchy hooks (3–6 words) and tight captions that stay readable above platform controls. |
| **Explainers & educational** | One idea per beat. Everyday Egyptian syntax with accurate technical, scientific, or business terms kept clear and consistent. |
| **Vlogs, street & comedy** | Keep the speaker’s personality, idioms, and comedic timing. Do not sanitize colloquial phrasing into neutral textbook wording. |

## Egyptian Arabic ASR error taxonomy

ASR models trained heavily on Modern Standard Arabic or other Arabic dialects mishear spoken Egyptian in predictable ways. Always read the full transcript for topic and speaker context first, then check each segment against these patterns:

| Phonetic / linguistic shift | Common ASR mistakes | Intended Egyptian |
|---|---|---|
| **Emphatic collapse (`ظ/ض` ↔ `ز`)** | «بالزبط»، «بوز / بوزوا»، «مصبوط»، «زرف» | «بالظبط»، «باظ / بوظوا»، «مظبوط»، «ظرف» |
| **Sibilant swap (`ص` ↔ `س`)** | «البوسة»، «اسل»، «ساحب»، «بسيت» | «البوصة»، «أصل»، «صاحب»، «بصّيت» |
| **Interdental shift (`ذ` → `ز/د`, `ث` → `ت/س`)** | «كزا»، «دكي»، «تلاته»، «مسلاً» | «كذا»، «ذكي»، «تلاتة»، «مثلاً» |
| **Dental stop swap (`ت` ↔ `د/ط`)** | «داهت / تاهد»، «توب»، «دوقتي» | «تاهت»، «طب»، «دلوقتي» |
| **Glottalized `ق` (`ق` → `أ/ء`)** | «آل»، «أول»، «أعد»، «دئيئة» | «قال»، «قول»، «قعد»، «دقيقة» |
| **Hard Egyptian `ج` (/g/ → `ك/ش/غ`)** | «ولا حاشا»، «كيب»، «مكال»، «مكود» | «ولا حاجة»، «جيب»، «مجال»، «موجود» |
| **Negation & clitic fusion (`ما…ش`, `بـ`, `هـ`)** | «ما اعرف شي»، «ما قلت لك ش»، «عشاء»، «ما في شي» | «ماعرفش»، «ماقولتلكش»، «عشان»، «مفيش» |
| **Word-boundary splits** | «يجيبهم ترجم»، «واحد ناسة»، «اللي اقول لي» | «يجيبوا مترجم»، «واحد نسي»، «قول لي» |
| **Rapid elision & everyday words** | «دلوأتي»، «الزاي»، «النهار ده»، «عيز» | «دلوقتي»، «إزاي»، «النهارده»، «عايز» |
| **Idioms & colloquial phrases** | «زي الفرق»، «علّى طول»، «في السريع كده» | «زي الفل»، «على طول»، «في السريع كده» |
| **English / tech code-switching** | «الكونتراكت»، «ديبلوي»، «البرفورمانس»، «الكلاينت» | «الـcontract»، «deploy»، «الـperformance»، «الـclient» (or established Arabic borrowings like «موبايل»، «إيميل»، «لينك»، «سيرفر») |
| **Numbers, dates & currencies** | «الف تسانية تسعة سعين»، «خمستلاف»، «عشرين في المية» | «1999»، «5,000»، «20%» (keep one consistent numeral style across the file) |
| **Silence / music hallucinations** | «اشتركوا في القناة»، «شكراً للمشاهدة»، repeated random words during silence or intro/outro music | Delete hallucinated segments that do not match spoken audio |

## Two-pass transcript repair workflow

1. **Read globally before editing.** Skim the full raw transcript first to establish the topic, speaker roles, recurring proper nouns, and register. Do not fix isolated cues without context.
2. **Preserve timestamps strictly.** Never modify `start` or `end` timestamps in JSON or SRT files unless deliberately splitting an overly long cue into proportional sub-cues.
3. **Repair sound-alikes; never translate to MSA.** Fix misheard consonants, broken word boundaries, and garbled terms while keeping authentic Egyptian syntax («اللي»، «عشان»، «مش»، «بـ/هـ»).
4. **Never fabricate unclear speech.** If a phrase cannot be recovered reliably from phonetic similarity + context, keep the closest faithful wording or mark it `[غير واضح]`.
5. **Match output mode to the job:**
   - **Verbatim / cutting transcript:** Keep false starts, banter, and speaker stumbles intact so editors can identify clean takes and exact cut points.
   - **Viewer-facing captions (`.srt`):** Trim pure stumbles or duplicate filler words only when they hurt readability, without changing what the speaker meant.

## Writing Whisper hints before transcribing

Before running local Whisper (`local-whisper-mcp` or `whisper.cpp`), prepare **5–8 high-leverage hint terms** to prevent phonetic errors upfront:
- **Speaker names & nicknames** (especially short or uncommon names)
- **Product, app, brand, or place names** (in the exact script you want: Arabic or English)
- **2–3 core domain terms** (technical loanwords, acronyms, or specialist vocabulary)
- **1–2 tricky colloquial terms** that commonly collide with homophones in your topic

Keep the hint list short (about 5–8 terms). Long hint strings or full sentences can trigger phrase-repetition loops on longer recordings.

## Mobile & vertical subtitle rules (9:16)

- **Line budget:** 1–2 short lines per cue, **32–40 characters per line** (~4–7 words) so captions stay legible above TikTok/Reels/Shorts overlays.
- **Clean line breaks:** Wrap at natural phrase boundaries. Avoid splitting a preposition from its noun, splitting `ما ... ش` negation, or leaving a lone conjunction («و»، «أو»، «بس») stranded at the end of a line.
- **Mixed Arabic + English (BiDi):** Keep short English terms clean inline (`الـAPI`, `React`, `deploy`). When an English phrase is long, place it on its own line so RTL/LTR punctuation does not jump.

## Hooks, beat callouts, and voiceover scripts

- **On-screen hooks (3–6 words):** Lead with curiosity, contrast, or a concrete problem in spoken Egyptian—avoid formal news-headline nouns («أهمية…»، «كيفية…»، «أسباب…»).
  - Stiff MSA: «كيفية تحسين أداء التطبيق وتقليل وقت التحميل»
  - Natural Egyptian: «إزاي تسرّع تطبيقك في 3 خطوات؟»
  - Stiff MSA: «خطأ شائع يؤدي إلى فقدان العملاء أثناء التسجيل»
  - Natural Egyptian: «الغلط اللي بيطفّش العملاء وقت التسجيل»
- **Beat callouts:** Highlight the twist, number, comparison, or punchline in 2–5 words («الفرق في 3 ثواني»، «مش مشكلة كود!»، «النتيجة بعد أسبوع»).
- **Voiceover scripts:** Read every line aloud. Replace nested clauses with short two-beat sentences. In product demos, match the exact button or screen name visible in the recording.
