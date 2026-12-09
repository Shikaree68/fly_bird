<p align="center"><sub><b>Русский</b> · <a href="#english">English</a></sub></p>

# fly_bird

[![CI](https://github.com/Shikaree68/fly_bird/actions/workflows/ci.yml/badge.svg)](https://github.com/Shikaree68/fly_bird/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

Учебная 2D-игра в стиле Flappy Bird для Windows: птица летит между трубами,
собирает яблоки и набирает очки. Графика — консольные символы, ввод — клавиши.

## Управление

- `Space` — взмах крыльями.
- `R` — перезапуск после проигрыша.
- `Esc` — выход из игры.
- Красные квадраты — яблоки, по 50 очков за каждое.
- Столкновение с трубой завершает игру; рекорд сохраняется в `HiScore.txt`.

## Сборка и запуск

1. Откройте `SYCHEV.sln` в Visual Studio 2019 (набор инструментов `v142`).
2. Соберите решение в конфигурации `Release` или `Debug`.
3. Запустите `GameTemplate.exe`.

Проект рассчитан на Windows и использует консольный вывод; сторонних
зависимостей нет.

## Структура

- `Engine.*`, `Game.*`, `GameManager.*` — игровой цикл и состояние.
- `Bird.*`, `Tube.*`, `Apples.*` — игровые объекты.
- `Print.*` — отрисовка в консоли.
- `Structs.h` — общие структуры.
- `SYCHEV.sln`, `GameTemplate.vcxproj` — решение и проект Visual Studio.

## English

An educational Flappy Bird-style 2D console game for Windows. Press `Space` to
flap, `R` to restart after a crash, `Esc` to exit; red squares are apples worth
50 points each and the high score is stored in `HiScore.txt`. Open
`SYCHEV.sln` in Visual Studio 2019 (`v142`), build and run `GameTemplate.exe`.

## Лицензия

MIT — см. [LICENSE](LICENSE).
