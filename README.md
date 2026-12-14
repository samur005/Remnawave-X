<!-- Remnawave X project landing page. Upstream attribution is below. -->
![Remnawave X — независимая сборка на базе Remnawave](assets/remnawave-x-readme.svg)

[![Установка и обновление](https://img.shields.io/badge/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0_%D0%B8_%D0%BE%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-1f6feb?style=flat-square)](#установка-remnawave-x) [![Релизы](https://img.shields.io/badge/%D0%A0%D0%B5%D0%BB%D0%B8%D0%B7%D1%8B-30363d?style=flat-square)](https://github.com/samur005/Remnawave-X/releases) [![Telegram: Remnawave X](https://img.shields.io/badge/Telegram-Remnawave_X-168c89?style=flat-square&logo=telegram&logoColor=white)](https://t.me/remnawave_x)

## Установка Remnawave X

**Перед началом:** подготовьте чистый VPS с Debian 11/12 или Ubuntu 22.04/24.04, доступ `root` и отдельные домены панели, подписки и ноды, указывающие на IP сервера. Для первого запуска на одном VPS проверьте, что `80/tcp` и `443/tcp` не заняты. Docker и Docker Compose установит скрипт.

1. Запустите в Bash под `root`:

   ```bash
   bash <(curl -Ls https://raw.githubusercontent.com/samur005/remnawave-reverse-proxy-X/refs/heads/main/install_remnawave.sh)
   ```

2. В меню выберите **«Установка компонентов Remnawave X»** → **«Панель и нода на одном сервере»**.
3. Когда установщик предложит редакцию, выберите **Remnawave X**, затем укажите веб-сервер (NGINX или Caddy) и домены.

**Обновление существующей панели:** сделайте резервную копию, затем запустите `rr` → **«Управление панелью и компонентами»**. Для обычного обновления не выбирайте переустановку.

[Полная инструкция по установке и обновлению](https://github.com/samur005/remnawave-reverse-proxy-X/blob/main/docs/install.md) · [Исходник установочного скрипта](https://raw.githubusercontent.com/samur005/remnawave-reverse-proxy-X/refs/heads/main/install_remnawave.sh)

## Что добавлено в Remnawave X

- **Дополнительные протоколы: qWDTT, AmneziaWG (AWG), olcRTC, AnyTLS, NaiveProxy и mieru.** Для каждого в панели есть отдельный раздел. Все шесть настраиваются на выбранных нодах и работают вне Xray. AnyTLS и NaiveProxy используют общий сервис sing-box на ноде; им не нужны два отдельных процесса. [Инструкция по настройке qWDTT и AmneziaWG](https://github.com/samur005/remnawave-reverse-proxy-X/blob/main/docs/install.md).
- **Мониторинг серверов.** Характеристики сервера панели и раскрываемый блок «Ресурсы» на карточках нод.
- **Управление хостами.** Показать или скрыть хост в подписке, не отключая его.
- **Управление инбаундами.** Добавление из меню профиля и выбор нескольких инбаундов для удаления.

## Авторы и лицензия

Спасибо команде [Remnawave](https://github.com/remnawave), [eGames](https://github.com/eGamesAPI) и всем контрибьюторам исходных проектов. [Remnawave X от samur005](https://github.com/samur005/Remnawave-X) — независимый форк, а не официальная сборка команды Remnawave. [samur005](https://github.com/samur005) поддерживает сборку и её доработки; авторство исходного кода остаётся за его авторами.

Этот репозиторий распространяется под [GNU AGPL‑3.0](LICENCE). Лицензия разрешает копирование и модификацию. При распространении сохраняйте уведомления об авторских правах и соблюдайте условия AGPL, включая предоставление соответствующих исходников. Если пользователи работают с вашей модифицированной версией по сети, предоставьте им возможность получить её исходный код. Лицензии отдельных компонентов указаны в их репозиториях.

### Благодарности и оригиналы

| Компонент Remnawave X | Оригинальный репозиторий |
| --- | --- |
| [Панель](https://github.com/samur005/Remnawave-X) | [`remnawave/panel`](https://github.com/remnawave/panel) |
| [Backend](https://github.com/samur005/backend-X) | [`remnawave/backend`](https://github.com/remnawave/backend) |
| [Frontend](https://github.com/samur005/frontend-X) | [`remnawave/frontend`](https://github.com/remnawave/frontend) |
| [Агент ноды](https://github.com/samur005/node-X) | [`remnawave/node`](https://github.com/remnawave/node) |
| [Страница подписки](https://github.com/samur005/subscription-page-X) | [`remnawave/subscription-page`](https://github.com/remnawave/subscription-page) |
| Шаблоны (оригинальный каталог) | [`remnawave/templates`](https://github.com/remnawave/templates) |
| [Установщик и reverse proxy](https://github.com/samur005/remnawave-reverse-proxy-X) | [`eGamesAPI/remnawave-reverse-proxy`](https://github.com/eGamesAPI/remnawave-reverse-proxy) |

**Ресурсы оригинального проекта:** [документация Remnawave](https://docs.rw) · [релизы Remnawave](https://github.com/remnawave/panel/releases) · [Telegram оригинального проекта](https://t.me/remnawave).
