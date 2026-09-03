# figma-text-autofix-spell-dictionary

Орфографический словарь для плагина [figma-text-autofix-plugin](https://github.com/butsena/figma-text-autofix-plugin).

## Файлы

| Файл | Назначение |
|---|---|
| `ru_RU.aff` | Affix-правила Hunspell |
| `ru_RU.dic` | Базовые леммы (~146 000) |
| `spell-supplement.txt` | Доменные слова (недвижимость / UI), которых нет в ru_RU |
| `spell-whitelist.txt` | Бренды и аббревиатуры — не помечать как ошибку |

Плагин при старте качает эти файлы с `main`; при ошибке — fallback из бандла.

## Как править

- **Новое доменное слово** (должно проходить проверку) → `spell-supplement.txt`, одно слово на строку.
- **Бренд / аббревиатура** (не ошибка, но и не «исправлять») → `spell-whitelist.txt`.
- `ru_RU.*` обычно не трогаем вручную — это LibreOffice / Freedesktop dictionaries.

## Лицензия словаря

`ru_RU.aff` / `ru_RU.dic` — из пакета [dictionary-ru](https://github.com/wooorm/dictionaries/tree/main/dictionaries/ru) (LibreOffice), **BSD-3-Clause**.
