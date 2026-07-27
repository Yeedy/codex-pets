# codex-pets
Pets made by myself

## Pets

| Pet | Character |
|---|---|
| [tayama-smoke](tayama-smoke/) | 田山小姐 —— 《躲在超市门口抽烟的二人》田山(同人非官方) |
| [chizuru-mizuhara/striped-blouse](chizuru-mizuhara/striped-blouse/) | 水原千鹤（条纹衫）—— 《彼女、お借りします》第42卷封面造型(同人非官方) |
| [curry-dog](curry-dog/) | 咖喱狗 —— aespa Winter 的白色毛绒小狗应援角色（同人非官方） |

## Install (Codex desktop pet)

Each pet folder is an install unit: `pet.json` + `spritesheet.webp` (8×11 atlas, 192×208 cells, `spriteVersionNumber: 2`).

```sh
mkdir -p ~/.codex/pets/tayama-smoke
cd ~/.codex/pets/tayama-smoke
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/tayama-smoke/pet.json
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/tayama-smoke/spritesheet.webp
```

水原千鹤（条纹衫）:

```sh
mkdir -p ~/.codex/pets/chizuru-striped
cd ~/.codex/pets/chizuru-striped
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/chizuru-mizuhara/striped-blouse/pet.json
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/chizuru-mizuhara/striped-blouse/spritesheet.webp
```

咖喱狗:

```sh
mkdir -p ~/.codex/pets/curry-dog
cd ~/.codex/pets/curry-dog
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/curry-dog/pet.json
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/curry-dog/spritesheet.webp
```

Then refresh the pet list in Codex; if a stale cache shows up, restart Codex once.

## Notes

- Fan-made and unofficial; character rights belong to the original authors / publishers.
- `chizuru-mizuhara/` keeps shared `outfit-references/` plus one subdirectory per skin (e.g. `striped-blouse/`).
