# JLPT N1 Past Exam Practice Log

[中文](README.md) | [日本語](README.ja.md) | **English**

N1 past exams from 2010–2020 (21 sittings), with my answers, error notes and a running list of tested points.

> **Error notebook (web page, private link, viewable only by me)**: <https://claude.ai/artifact/Y2uW6UvL6vZw3mfGwjtD8K>
> 218 missed questions (2010-07 to 2018-12). Answers are hidden at first and the explanation appears after choosing again. Filter by sitting, question type or cause.
> Everything comes from `错题笔记/` and `积累/`; those two folders are the source.
>
> **Random drill (web page, private link)**: <https://claude.ai/artifact/Q8rpME79CAgnRJwyMAN6s4>
> Every question from sections 1–6 of each sitting I've done (720 so far), shuffled regardless of right or wrong. The source is `随机题本/data/`.

(The folders and notes are written in Chinese.)

## Folder structure

```
题/          past exam and explanation PDFs (ignored by .gitignore, not in the repo)
答题卡/      my raw answers, one file per sitting
答案/        answer keys prepared in advance, one file per sitting
错题笔记/    per-question corrections + explanations, one file per sitting (_模板.md is the template to copy)
积累/        lists of tested points accumulated across sittings — the main material for review
随机题本/    question data for the random drill page (data/ has one file per sitting) + template + build.js
工具/        scripts for reading PDFs; see 工具/README.md
```

`题/` is not in the repo: it's large (362 MB) and is copyrighted material from 尚岸日语.
When moving to another machine, copy just that folder; everything else is in git.

## How I use it

1. After finishing a sitting, write the answers grouped by section into `答题卡/YYYY-MM.md`
2. Check answers — first `答案/YYYY-MM.md`; for sittings without one, take them from page 1 of `题/.../【2】…答案解析…-版本1.pdf`
3. Copy `错题笔记/_模板.md` to `错题笔记/YYYY-MM.md` and correct each question
4. Copy the **tested points** (not whole questions) into the two lists in `积累/`, noting the source
5. Update the progress table below
6. Add all 40 questions of the sitting to `随机题本/data/YYYY-MM.js`, run `node 随机题本/build.js`, then update the random drill page

For review I only read the two lists in `积累/` and the web error notebook; the error notes are for looking things up.

## Answer sheet format

Group by section number (`1.` `2.` … mean 問題1, 問題2, not question numbers), one answer per line:

```
1.
4
2
4

2.
3
2
```

## N1 sections and question numbers

| Section | Questions | Content |
| --- | --- | --- |
| 問題1 | 1-6 | Kanji reading |
| 問題2 | 7-13 | Contextually defined expressions |
| 問題3 | 14-19 | Paraphrases |
| 問題4 | 20-25 | Usage |
| 問題5 | 26-35 | Grammar form |
| 問題6 | 36-40 | Sentence composition (★ questions) |
| 問題7 | 41-45 | Text grammar |
| 問題8-13 | 46-70 | Reading |
| Listening 1-5 | — | Task-based / point / summary / quick response / integrated comprehension |

## Progress

Scores are for **sections 1–6 (questions 1–40)** only; reading and listening haven't been started.

| Sitting | Score | Notes |
| --- | --- | --- |
| **2010-07** | **29 / 40** | [错题笔记/2010-07.md](错题笔记/2010-07.md) |
| **2010-12** | **28 / 40** | [错题笔记/2010-12.md](错题笔记/2010-12.md) |
| **2011-07** | **27 / 40** | [错题笔记/2011-07.md](错题笔记/2011-07.md) |
| **2011-12** | **26 / 40** | [错题笔记/2011-12.md](错题笔记/2011-12.md) |
| **2012-07** | **26 / 40** | [错题笔记/2012-07.md](错题笔记/2012-07.md) |
| **2012-12** | **22 / 40** | [错题笔记/2012-12.md](错题笔记/2012-12.md) |
| **2013-07** | **29 / 40** | [错题笔记/2013-07.md](错题笔记/2013-07.md) |
| **2013-12** | **23 / 40** | [错题笔记/2013-12.md](错题笔记/2013-12.md) |
| **2014-07** | **24 / 40** | [错题笔记/2014-07.md](错题笔记/2014-07.md) |
| **2014-12** | **26 / 40** | [错题笔记/2014-12.md](错题笔记/2014-12.md) |
| **2015-07** | **32 / 40** | [错题笔记/2015-07.md](错题笔记/2015-07.md) |
| **2015-12** | **30 / 40** | [错题笔记/2015-12.md](错题笔记/2015-12.md) |
| **2016-07** | **29 / 40** | [错题笔记/2016-07.md](错题笔记/2016-07.md) |
| **2016-12** | **29 / 40** | [错题笔记/2016-12.md](错题笔记/2016-12.md) |
| **2017-07** | **27 / 40** | [错题笔记/2017-07.md](错题笔记/2017-07.md) |
| **2017-12** | **34 / 40** | [错题笔记/2017-12.md](错题笔记/2017-12.md) |
| **2018-07** | **26 / 40** | [错题笔记/2018-07.md](错题笔记/2018-07.md) |
| **2018-12** | **35 / 40** | [错题笔记/2018-12.md](错题笔记/2018-12.md) |
| 2019-07 | | answer key ready |
| 2019-12 | | answer key ready |
| 2020-12 | | answer key ready |

The July 2020 exam was cancelled because of the pandemic.

## Tools

The PDFs in `题/` are either text-based or scanned. Text is extracted from text PDFs with `工具/pdf_text.py`;
scanned ones are rendered to PNG (`工具/render_pdf.ps1` on Windows, `工具/render_pdf.swift` on macOS).
Both use only what the OS provides, with no need to install poppler. See [工具/README.md](工具/README.md).
