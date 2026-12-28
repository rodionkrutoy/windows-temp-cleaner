# win-cleaner

Скрипт для очистки Windows от временных файлов и кэша браузеров.
Он сначала считает, сколько места можно освободить, и ничего из этого
не удаляет без вашего согласия.

## Что очищается

- временные файлы пользователя и Windows
- дампы сбоев программ
- кэш Chrome, Edge и Firefox
- корзина (по отдельному подтверждению)

Также скрипт показывает самые крупные файлы в «Загрузках», но не трогает их.

## Как запустить

Скачайте и распакуйте репозиторий, закройте браузеры и запустите `run.bat`.
Нужна Windows 7 или новее, устанавливать ничего не требуется.

## Безопасность

Файлы младше двух дней остаются на месте. По ссылкам и junction скрипт
не переходит. Занятые файлы пропускаются. Удалённое из временных папок
и корзины восстановить обычными средствами нельзя.

---

# win-cleaner (English)

A script that cleans temporary files and browser cache on Windows.
It first calculates how much space can be freed and deletes none of it
without your confirmation.

## What gets cleaned

- user and Windows temporary files
- application crash dumps
- Chrome, Edge and Firefox cache
- Recycle Bin (asks separately)

It also lists the largest files in Downloads without touching them.

## Usage

Download and unzip the repository, close your browsers and run `run.bat`.
Requires Windows 7 or later, nothing to install.
The prompts are in Russian: type `да` to confirm.

## Safety

Files newer than two days are kept. Links and junctions are not followed.
Files in use are skipped. Files deleted from temp folders or the Recycle Bin
cannot be restored by normal means.
