You can specify the deck of the cards in **deck Page Property** or  **deck Block Property**. When both of them are declared, deck Block Property takes priority.

**Example 1**
```md
deck:: [[Tutorial]]
```
```md
deck:: Tutorial 2
The capital of Japan is {{cloze Tokyo}}.
```
<p align="center">
      <img alt="DeckTut1.gif" width="640px" src="https://user-images.githubusercontent.com/49021233/145707349-632ff6ae-4f11-43d6-a04b-3e1e35bfd18c.gif" />
</p>

> Nested decks be specified in deck property of pages and blocks by using the / or :: character as separator. https://github.com/debanjandhar12/logseq-anki-sync/releases/tag/v2.2.0

> If the block which generates anki cards is in a page under some namespace, then the default deck will be that of the namespace instead of "Default". https://github.com/debanjandhar12/logseq-anki-sync/releases/tag/v2.2.0