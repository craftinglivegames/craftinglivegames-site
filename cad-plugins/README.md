# Каталог плагинов CLG AI CAD

Эта папка — статический источник данных для окна «Каталог плагинов» в CLG AI CAD.
Отдельной веб-страницы здесь нет: витрина открывается только внутри САПР
(в диалоговом окне), а в обычном браузере по адресу папки показывается 404.

## Файлы

- `catalog.json` — список бесплатных плагинов и метаданные.
- `archives/<id>-<version>.zip` — архивы плагинов.

Приложение CLG AI CAD скачивает `catalog.json` по HTTPS, показывает карточки,
при нажатии «Установить» скачивает архив с этого же сайта, проверяет SHA-256,
безопасно распаковывает (без путей `..`, абсолютных путей и symlink), проверяет
`manifest.json` и `api_version` и подключает плагин без перезапуска.

## Формат `catalog.json`

```json
{
  "schema": 1,
  "updated": "2026-12-24",
  "submit_url": "https://github.com/craftinglivegames/craftinglivegames-site/issues/new?template=plugin-submission.yml",
  "plugins": [
    {
      "id": "gear_cylindrical",
      "name": "Зубчатое колесо цилиндрическое",
      "version": "1.0.0",
      "api_version": "0.1",
      "type": "generator",
      "category": "geometry",
      "icon": "settings",
      "description": "Краткое описание",
      "author": "CraftingLiveGames",
      "permissions": [],
      "provides": ["part", "spec_rows"],
      "archive": "archives/gear_cylindrical-1.0.0.zip",
      "sha256": "<64 hex-символа SHA-256 архива>",
      "size": 6334,
      "updated": "2026-12-24"
    }
  ]
}
```

- `archive` — только относительный путь внутри `cad-plugins/` (без `https://`
  и `..`).
- `sha256` — обязателен: при несовпадении плагин не устанавливается.
- В архиве в корне должны быть `manifest.json` и `generator.py` (или `plugin.py`;
  для плагинов v2 — файл из поля `entry`). Служебные `__pycache__`, `.git`,
  скрытые файлы и `*.pyc` в архив не кладём.
- `id` в `manifest.json` должен совпадать с `id` в каталоге.
- Секреты, токены и приватные ключи в этот публичный репозиторий класть нельзя.
- Архивы и `catalog.json` публичны (это GitHub Pages), поэтому не храните здесь
  ничего, что нельзя показывать всем.

## Добавить свой плагин

Создайте Issue по шаблону «Плагин для каталога CLG AI CAD» в репозитории сайта
и приложите ZIP-архив плагина. После проверки плагин появится в `catalog.json`.
