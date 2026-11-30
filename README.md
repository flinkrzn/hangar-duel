# Hangar Duel

Игра DmiTRICH для Windows x64. В текущей версии две карты, меню на русском языке, настройки экрана, графики и звука.

**[Скачать полную сборку игры](https://github.com/flinkrzn/hangar-duel/releases/latest)**

## Установка и запуск

1. Откройте выпуск и скачайте **HangarDuel-Pustoshi-20261130.zip** в разделе **Assets**.
2. Распакуйте весь ZIP в отдельную папку и запустите **HangarDuel.exe**. Unity устанавливать не нужно.

## Карты

- **Пустоши** — одиночный осмотр ночного посёлка. В меню выберите **Карты → Пустоши → Играть → Войти на карту**.
- **Ангар** — одиночный осмотр и сетевая дуэль. Для одиночного запуска выберите **Карты → Ангар → Играть → Войти на карту**.

## Как сыграть с другом

1. Оба скачайте и запустите одну версию игры.
2. Создатель открывает **Мультиплеер**, оставляет режим **Интернет** и нажимает **Создать комнату**.
3. После загрузки нажмите **Esc → Мультиплеер → Скопировать код** и отправьте его другу.
4. Друг вводит код в разделе **Мультиплеер** и нажимает **Подключиться**. Создатель остаётся в игре, пока открыт матч.

## Управление

| Клавиша | Действие |
|---|---|
| WASD / мышь | Движение / обзор |
| ЛКМ / ПКМ | Стрельба от третьего лица / прицеливание от первого лица |
| Пробел / левый Ctrl | Прыжок / приседание |
| C на бегу | Подкат |
| R / V | Перезарядка / режим огня |
| L / Esc | Фонарик / меню |

## English


Windows playtest build of a two-player shooter set in an industrial hangar.

## Download

Open **Releases** and download `HangarDuel-Pustoshi-20261130.zip`. Extract the entire archive before launching `HangarDuel.exe`. Unity is not required. Both players must use the same version.

## Maps

- **Hangar** supports offline exploration and online duels.
- **Pustoshi** is a moonlit settlement for offline play. Select **Карты → Пустоши → Играть → Войти на карту**.

## Play with a friend

1. Open **Multiplayer** and keep **Internet** selected.
2. The host selects **Create Room**. After entering the hangar, press **Escape → Multiplayer → Copy Code** and share the invitation code with the other player.
3. The other player enters that code and selects **Connect**.
4. Use **Escape → Multiplayer → End Match** to leave.

The current game interface uses Russian labels: **МУЛЬТИПЛЕЕР**, **СЕТЬ: ИНТЕРНЕТ**, **СОЗДАТЬ КОМНАТУ**, **СКОПИРОВАТЬ КОД**, **ПОДКЛЮЧИТЬСЯ**.

The host must stay in the game. The room supports two players and contains no bots. **Enter Hangar** on the home screen starts an offline preview.

## Creator and menu music

Created by **DmiTRICH**. The original ambient score **Night Signal** is included under CC0 1.0. Menu music has an independent volume slider in Settings → Audio, fades out during gameplay and resumes in menus.

## Controls

| Input | Action |
|---|---|
| WASD / mouse | Move / look |
| Left mouse | Third-person fire |
| Right mouse | First-person aim |
| Space | Jump |
| Left Ctrl | Crouch |
| C while running | Slide |
| R / V | Reload / switch fire mode |
| L / Escape | Flashlight / menu |

Display, graphics, framerate and sound settings are available from the menu.

## Build contents and validation

This repository distributes the playable build and instructions; the Unity project and raw third-party assets are not included. The release contains the hangar, Manny, online duel, new frontend, loading screen and custom cursor.

Verified with an Editor host and a standalone client joining the same internet room: two participants at opposite spawn points, health replication, menu access and clean session exit. A second physical computer and its network have not yet been tested.

## Access

This repository and its releases are public. Anyone with the release link can download the game without an invitation.

Third-party assets retain their original licenses. The included Roboto Condensed font uses the SIL Open Font License; its license is included in the game archive.
