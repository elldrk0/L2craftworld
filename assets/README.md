# L2craftworld — Папка власних асетів L2 C4

Сюди можна класти власні або оригінальні асети Lineage 2 (Chronicle 4).
Якщо якогось файлу ще немає — гра автоматично показує стилізований плейсхолдер без помилок.

## Структура папок та назви файлів

- `public/assets/icons/` — іконки 32×32 (`.png`), наприклад:
  - `adena.png`, `short_sword.png`, `broad_sword.png`, `gladius.png`, `saber.png`, `sword_of_revolution.png`
  - `lesser_healing_potion.png`, `mana_potion.png`, `soulshot_ng.png`, `recipe_ng.png`, `recipe_d.png`
  - `skill_attack.png`, `skill_power_strike.png`, `skill_mortal_blow.png`, `skill_ultimate_defense.png`, `skill_pickup.png`, `skill_spoil.png`, `skill_sweep.png`
- `public/assets/sprites/characters/` — спрайти або спрайт-листи персонажів (`.png`):
  - `human_fighter.png`, `dwarf_fighter.png`
- `public/assets/sprites/monsters/` — спрайти мобів (`.png`):
  - `gremlin.png`, `elpy.png`, `keltir.png`, `wolf.png`, `orc.png`, `skeleton.png`
- `public/assets/backgrounds/` — 2D-фони локацій 16:9 (`.jpg` або `.png`):
  - `talking_island.jpg`, `elven_ruins.jpg`, `ruins_of_agony.jpg`
- `public/assets/audio/sfx/` — звукові ефекти (`.ogg` або `.mp3`):
  - `sword_hit.ogg`, `crit_hit.ogg`, `soulshot.ogg`, `adena_drop.ogg`, `level_up.ogg`
- `public/assets/audio/bgm/` — музика локацій і міст (`.mp3` або `.ogg`):
  - `talking_island.mp3`, `gludio.mp3`

Повний список зареєстрованих ключів дивись у `src/game/assets/manifest.ts`.
