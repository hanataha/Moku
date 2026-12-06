# Moku 🌲 木材加工 初級 Study & Daily Quiz

A phone-friendly study site for the 木材加工技能評価試験 実技 初級 (exam date: 2026-12-10).

Live: https://hanataha.github.io/Moku/

## What's inside
- **ホーム**: exam countdown, today's quiz, streak.
- **学ぶ (Learn)**: lessons for 課題1–7, exam rules, background, and the textbook chapters 1–5 and the back pages (産業・JAS規格・木材の知識・製材機械・製材作業・乾燥/検査・安全衛生).
- **単語 (Flashcards)**: ~150 exam words, tap to flip.
- **クイズ (Quiz)**: 25 questions per day, chosen by date; new random set; topic filter; official ○× sample; 公式テキスト参考問題; review of mistakes. Score and explanations (Japanese + English) after finishing.
- **記録 (Progress)**: scores, streak, accuracy by topic, missed questions. Saved in the browser's localStorage only.

Question labels:
- 「公式サンプル」: from the official sample sheet (10 questions).
- 「公式テキスト」: the review questions (参考問題) printed in the textbook (chapters 1–5; answers from the book's answer key on p.46). Answers are confirmed by the book's answer key (p.46).
- 「⚠ 先生に確認」: the answer is not certain. Please check with your teacher.
- 「練習問題」: our own practice questions based on the textbook. Not real exam questions.

## Files
- `index.html`, `style.css`, `app.js`: the site (no build step).
- `questions.js`: the question bank. Add new questions at the end with `TF(...)`, `MC(...)` or `ORD(...)` (see the comment at the top). Wrap a book review question in `T(...)` and an uncertain one in `U(...)`.
- `content.js`: lessons and vocabulary.

Run locally: open `index.html` in a browser, or `python3 -m http.server`.
