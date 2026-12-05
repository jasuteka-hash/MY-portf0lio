---
name: add-portfolio-section
description: Use this skill when adding or editing a section (project showcase, about, contact, etc.) in index.html, to keep the new markup visually consistent with the existing sections (color palette, typography, spacing, component patterns).
---

# セクション追加・編集の手順

既存の `index.html` から読み取れる、このサイトのデザインパターン:

1. 見出しは `SectionHeading` コンポーネント（`subtitle` / `title` / `light` props）を再利用する。新しい見出しパターンを個別に作らない。
2. 配色は既存のトークンに合わせる: 背景 `#fdfcf8`（白背景セクション）/ `zinc-900`（ダークセクション）、アクセント `emerald-900` / `emerald-800`、本文 `zinc-600` / `zinc-500`。
3. 見出しフォントは `font-serif`、英字ラベル・ボタン文言は `tracking-widest` または `tracking-[0.2em]` 以上 + uppercase 気味の表記で統一する。
4. セクションの縦余白は `py-32`（バナー系は `py-20`）、横幅は `max-w-7xl` または `max-w-5xl` を基準にする。
5. 画像は `object-cover` + `group-hover:scale-105〜110` + `duration-700` 程度のトランジションを踏襲する。
6. ボタンは `bg-emerald-900 text-white` を基本に、`hover:bg-emerald-800` と `transition-colors` を付ける。
7. 新規セクションを追加したら、`Navbar` 内の `navLinks` 配列にリンクを追加する必要があるか確認する。
8. 編集が終わったら、JSX として崩れていないか（タグの閉じ忘れ、`key` prop の有無など）を確認する。
