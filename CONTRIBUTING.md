# Contributing

*[Résumé en français](#en-français)*

Thank you for helping the STeaMi projects! This guide applies to the
repositories that have no contribution guide of their own.

**The repository comes first.** If its README or its own `CONTRIBUTING.md` says
something different, follow it. In a fork, keep the style of the original
project. If the README says that the repository is generated, contribute to the
source repository it names.

## Steps

1. **Open an issue** that describes the problem or the idea, or pick an existing
   one. For a security problem, follow the security policy instead.
2. **Create a branch** from the default branch, in your fork if you cannot write
   to the repository. Name it `<type>/<short-description>`, in lowercase with
   hyphens: `fix/broken-link`, `feat/add-light-sensor`.
3. **Make your change**, and run the checks described in the README, if any.
4. **Open a pull request** that mentions the issue (`Closes #12`). Keep it to one
   subject.
5. **Wait for the checks to pass** and answer the review comments. The pull
   request is then squashed into a single commit.

## Pull request title

The title follows [Conventional Commits](https://www.conventionalcommits.org/):

```text
<type>(<optional scope>): <description>
```

For example: `fix(display): correct the text position`.

| Type | Use |
| --- | --- |
| `feat` | New feature or content |
| `fix` | Correction |
| `docs` | Documentation only |
| `test` | Tests only |
| `refactor` | Reorganization that does not change the behavior |
| `style` | Formatting only |
| `ci` | Automated checks |
| `chore` | Maintenance |

## Language

Issues and pull requests are welcome in English or French. In files and titles,
use the language the repository already uses.

## License

Your contribution is published under the license of the repository.

## En français

Ce guide vaut pour les dépôts qui n'ont pas le leur. Le README ou le
`CONTRIBUTING.md` du dépôt passe toujours en premier. Dans un fork, garder le
style du projet d'origine. Si le README indique que le dépôt est généré,
contribuer au dépôt source qu'il nomme.

1. Ouvrir une issue, ou en choisir une. Pour un problème de sécurité, suivre la
   politique de sécurité.
2. Créer une branche `<type>/<description-courte>`, en minuscules avec des
   tirets : `fix/lien-casse`.
3. Faire la modification et lancer les contrôles décrits dans le README.
4. Ouvrir une pull request sur un seul sujet, qui cite l'issue (`Closes #12`).
   Son titre suit les Conventional Commits : `fix(ecran): corriger la position du
   texte`.
5. Attendre que les contrôles passent et répondre aux remarques. La pull request
   est ensuite fusionnée en un seul commit.

Les issues et les pull requests peuvent être écrites en français ou en anglais.
