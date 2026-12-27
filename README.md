# Hi, I'm Quirin 👋

I’m a software developer in training based in Basel, Switzerland. As a landscape gardener, I built dry stone walls and laid natural stone paving. Today I build web applications with JavaScript and TypeScript and explore how to search project notes with Python and SQLite.

[Visit my website](https://quirinpflaum.ch/)

## [PAI Showcase](https://github.com/quirinthedude/pai-showcase) · Python and SQLite FTS5

I started my personal AI project to find past decisions buried in long chat histories. That led me to a question I’m still working on. **How much of a question do the search results actually cover?**

This command-line demo uses sample texts and runs locally without a language model. Try these two queries with the [demo instructions](https://github.com/quirinthedude/pai-showcase/blob/main/README.md).

| Query | What the demo finds | Status |
| --- | --- | --- |
| What is in our control? | Two passages from Epictetus | `GROUNDED` |
| What is the recipe for chocolate cake? | No matching passage | `INSUFFICIENT_CONTEXT` |

The `--explain` option shows how the search ranks passages. A matching phrase can still leave part of a question unanswered, so I treat the status as a signal to inspect the evidence.

## Web projects

### [Memory](https://github.com/quirinthedude/memory) · TypeScript, SCSS and Vitest

[Play Memory](https://memory.quirinpflaum.ch/) · [Source code](https://github.com/quirinthedude/memory)

<p align="center">
  <a href="https://memory.quirinpflaum.ch/"><img width="640" src="assets/memory-code-vibes.png" alt="Code Vibes Memory game with a 6 by 6 board and four cards face up"></a>
</p>

In this two-player matching game, what happens if you leave before the result appears? A [regression test](https://github.com/quirinthedude/memory/blob/c8536bea6bfb44565785fa24a2287ecef30cd723/tests/ui/result-screen.test.ts#L84-L100) advances a simulated clock and checks that the cancelled timer leaves the screen empty.

### [Join](https://github.com/quirinthedude/Join-Showcase) · JavaScript and Firebase REST

[Try Join as a guest](https://join.quirinpflaum.ch/) · [Source code](https://github.com/quirinthedude/Join-Showcase)

<p align="center">
  <a href="https://join.quirinpflaum.ch/"><img width="640" src="https://raw.githubusercontent.com/quirinthedude/Join-Showcase/main/assets/screenshots/join.png" alt="Join Kanban board with tasks organised by status"></a>
</p>

We built this Kanban board as a team at the Developer Akademie. I worked on navigation, integrating HTML templates and adapting the layout to different screen sizes.

### [Angry Forrest](https://github.com/quirinthedude/Angry-Forrest) · JavaScript and Canvas

<p align="center">
  <a href="https://github.com/quirinthedude/Angry-Forrest"><img width="580" src="https://raw.githubusercontent.com/quirinthedude/Angry-Forrest/main/img/screenshots/intro-screen.png" alt="Angry Forrest title screen framed by jungle leaves"></a>
</p>

This C64-inspired platformer gave me a way to practise object-oriented JavaScript. The [Game class](https://github.com/quirinthedude/Angry-Forrest/blob/96500934f5e0d96c866ba43638d736c92df00368/js/models/Game.class.js) coordinates the intro, asset loading, gameplay and the transition to a win or a loss.

### [Pokédex](https://github.com/quirinthedude/PokemonCardDisplay) · JavaScript and REST

<p align="center">
  <a href="https://github.com/quirinthedude/PokemonCardDisplay"><img width="540" src="https://raw.githubusercontent.com/quirinthedude/PokemonCardDisplay/master/assets/pokemon.png" alt="Pokédex showing a grid of Pokémon cards with search and page controls"></a>
</p>

I used PokéAPI to build a searchable card collection. Opening a card can involve several requests. The [data loader](https://github.com/quirinthedude/PokemonCardDisplay/blob/f20c19ead7639023668b3e3edd27b8c553237559/js/fetches.js) checks HTTP responses and caches Pokémon and evolution data so that revisiting a card can reuse earlier results.

### [Fotogram](https://github.com/quirinthedude/fotogram) · JavaScript photo gallery

<p align="center">
  <a href="https://github.com/quirinthedude/fotogram"><img width="300" src="https://raw.githubusercontent.com/quirinthedude/fotogram/main/img/full/Ausgang.jpeg" alt="Kiwi and Litchi sitting on a garden path, looking towards the gate"></a>
</p>

My cats, Kiwi and Litchi, are plotting world domination at the garden gate. At least, that’s how I captioned this photo. The gallery loads thumbnails first and opens the full photo and its caption in a lightbox.
