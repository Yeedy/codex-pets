# codex-pets
Pets made by myself

## Pets

| Pet | Character |
|---|---|
| [tayama-smoke](tayama-smoke/) | 田山小姐 —— 《躲在超市门口抽烟的二人》田山(同人非官方) |

## Install (Codex desktop pet)

Each pet folder is an install unit: `pet.json` + `spritesheet.webp` (8×11 atlas, 192×208 cells, `spriteVersionNumber: 2`).

```sh
mkdir -p ~/.codex/pets/tayama-smoke
cd ~/.codex/pets/tayama-smoke
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/tayama-smoke/pet.json
curl -LO https://raw.githubusercontent.com/Yeedy/codex-pets/main/tayama-smoke/spritesheet.webp
```

Then refresh the pet list in Codex; if a stale cache shows up, restart Codex once.

## Notes

- Fan-made and unofficial; character rights belong to the original author (地主) / Square Enix.
- Hatching workspace (prompts, QA evidence, generation sources) is not included yet.
