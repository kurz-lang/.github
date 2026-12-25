# Helping with Kurz

Thank you for wanting to help. Each part of Kurz has a repository of its own:

| What it is about | Where |
|---|---|
| The language, its messages, speed, the standard library, the documentation | [kurz](https://github.com/kurz-lang/kurz) |
| A new library | A repository of your own, then one line in [libraries](https://github.com/kurz-lang/libraries) |
| VS Code | [vscode-kurz](https://github.com/kurz-lang/vscode-kurz) |
| Neovim | [kurz.nvim](https://github.com/kurz-lang/kurz.nvim) |
| An example program | [examples](https://github.com/kurz-lang/examples) |
| A comparison with another language | [benchmarks](https://github.com/kurz-lang/benchmarks) |

- **A problem:** open an issue with the shortest program that shows it, what you expected, and what happened.
- **A change:** for something small, send a pull request. For a new feature of the language, open an issue first, so that nobody works for nothing.
- **Tests:** each repository runs its tests after every push. In kurz, run `kurz run tests/run.kurz` first. [Changing the compiler](https://kurz-lang.github.io/kurz/#changing) explains the rest.
- **Style:** short, plain words in names, messages and text, and no comments that repeat the code.

A new function belongs in the standard library only if many different programs need it. Everything else is better as a package.
