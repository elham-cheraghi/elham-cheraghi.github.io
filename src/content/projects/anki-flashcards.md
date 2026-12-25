---
title: Anki Flashcards from a List of Words
description: A free website that turns English and German words into a ready Anki deck, with meanings, grammar, and example sentences.
technologies: [JavaScript, Python, SQLite, Wiktionary API]
category: Language learning
featured: true
repository: https://github.com/elham-cheraghi/anki-flashcards
demo: https://elham-cheraghi.github.io/anki-flashcards/
visual: cards
order: 2
---

I learn languages through English, and Anki helps me remember new words. Making the cards is the slow part: look up the word, choose a meaning, copy an example, check the plural. I wanted to write a few words and get the whole deck.

## How it works

Type a list such as `curious, Haus, ankommen`, tick the meanings you want, and download a file that opens in Anki. There is no account and nothing to install.

Everything is explained in English:

- **English words** get a short definition in simple language.
- **German words** get a translation, the article and plural, or the verb forms.

You don't need to type the basic form. *Häuser* leads to *das Haus*, and *went* leads to *go*.

## Behind the page

The meanings come from Wiktionary and Simple English Wiktionary, two free dictionaries. The page reads an entry, finds the grammar and examples, and moves rare or slang meanings out of the way.

An Anki deck is a small SQLite database inside a ZIP file, and the page builds it in the browser. Each word keeps the same ID, so adding it again updates the card and keeps your learning progress.

## A second way to use it

The project also includes a skill for Claude, the AI assistant. One short sentence, such as "Anki cards: curious, Haus", is enough to get a deck. Its definitions are written in simple words, and every meaning has an example.

Both ways use the same card design. The tests compare their cards and import a finished deck with Anki's own code.
