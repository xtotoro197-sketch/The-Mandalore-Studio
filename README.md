# The Mandalore Studio

Bibliothèque privée de styles d’animation faits en code (canvas/JS), sur la
structure de Lemo-Opuscar (`lemomo-ai/lemo-opuscar`), réduite à 4 styles.

## Styles

| Style | Dossier | Film de démo | Guide |
|---|---|---|---|
| Ukiyo-e | `styles/ukiyoe/` | *Toward the Mountain* | [`STYLE.md`](styles/ukiyoe/STYLE.md) |
| Chinese Ink Wash | `styles/ink-wash/` | *The Swordsman and the River* | [`STYLE.md`](styles/ink-wash/STYLE.md) |
| 16-bit Pixel RPG | `styles/pixel-rpg/` | *The Last Save Point* | [`STYLE.md`](styles/pixel-rpg/STYLE.md) |
| Scratch Film | `styles/scratch-film/` | *The Night Climb* | [`STYLE.md`](styles/scratch-film/STYLE.md) |

`styles/_template/` sert à créer un nouveau style. Aucun style personnel
(`styles/mien/`) n’était présent au moment de la constitution du dépôt :
le jour où il existe, le copier depuis `_template` et l’ajouter ici.

## Structure

- `core/` — moteur commun : rendu (`core/render/still.mjs`, `video.mjs`),
  polices, post-traitements, audio/voix.
- `docs/` — images et documentation d’assets du dépôt d’origine.
- `plugin/` — plugin/skill pour agent de code.
- `styleboard/` — code du site/board de présentation.
- `tools/` — scripts d’installation, de publication et de récupération d’assets.
- Guides à la racine : `AGENTS.md`, `DIRECTOR.md`, `TECHNIQUE.md`,
  `MAINTAINING.md`, `MY-STYLES.md` (pas de dossier `guides/` dans la source).
- `index.html` — studio web existant à la racine du dépôt.

## Rendre une image (vérifié)

```sh
# dépendances locales (non versionnées) : Node >= 20, modules + navigateur headless
npm install
node node_modules/playwright-core/cli.js install chromium-headless-shell

node core/render/still.mjs styles/pixel-rpg/demo 5 --q nosubs=1 --prefix px_ --out /tmp/px
# → /tmp/px/px_5.jpg
```

Sur une machine limitée (2 Go RAM, 2 CPU), un rendu vidéo se lance avec
`--workers 1` (voir l’aide de `core/render/video.mjs`).

## Ce qui n’est pas dans le dépôt

Volontairement léger : pas de `node_modules/`, `.venv/`,
`core/audio/instruments/`, ni de `.mp4`. Les `.gitignore` les excluent.
Les textures PolyHaven et les galeries d’images des styles non retenus ont
été retirées (provenance conservée dans `core/assets/polyhaven/SOURCES.md`) ;
les assets lourds se récupèrent avec `tools/fetch.sh` et la liste
`tools/assets.json`. Le workflow GitHub Pages de la source a été retiré :
il exige des releases de média qui n’existent pas dans ce dépôt.
