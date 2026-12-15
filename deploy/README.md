# MIKAN STUDIO — эксплуатация сервера

Сервер: `ssh mikan`, каталог `/opt/mikan`:

```
/opt/mikan/server/          исходники API (собираются в Docker)
/opt/mikan/deploy/          docker-compose.yml, Caddyfile, .env, data/
/opt/mikan/deploy/data/     mikan.db, uploads/ (фото), chat-photos/ (фото клиентов из чатов с ботом), backups/ (ежедневные копии БД)
```

Стек: контейнер `api` (Node.js, порт 3000 только внутри сети Docker) и `caddy` (80/443, автоматический HTTPS, проксирует на `api`).

## Первый запуск

1. На сервере должны быть Docker и плагин `docker compose`.
2. Создайте `.env` (один раз, деплой его не перезаписывает):
   ```bash
   ssh mikan 'mkdir -p /opt/mikan/deploy'
   scp deploy/.env.example mikan:/opt/mikan/deploy/.env
   ssh mikan 'nano /opt/mikan/deploy/.env'
   ```
   Обязательно: `JWT_SECRET` (`openssl rand -hex 32`), `ADMIN_PASSWORD`, `TELEGRAM_BOT_TOKEN`,
   `TELEGRAM_API_ROOT` (адрес Cloudflare Worker — Telegram с сервера заблокирован), `AI_API_KEY` (Polza).
3. Запустите `deploy/deploy.sh` со своего компьютера.
4. Войдите в приложение логином `ADMIN_LOGIN` / паролем `ADMIN_PASSWORD` и смените пароль.
5. Уведомления персоналу: в приложении «Настройки → Бот → код для рабочего чата», добавьте бота
   в рабочую группу Telegram и отправьте там `/staff <код>` (код действует 15 минут).

## Деплой обновлений

```bash
deploy/deploy.sh
```

Скрипт синхронизирует `server/` и `deploy/` (без `node_modules`, `data/`, `.env`), пересобирает образ,
перезапускает контейнеры и ждёт `/api/health`. Миграции БД применяются автоматически при старте.

## Импорт прайс-листа услуг

Скрипт заводит услуги из прайс-листа (`server/src/scripts/price-list.ts`) с картинками-обложками
(`server/assets/service-images`, лежат в образе) и, с `--link-history`, разбирает историю записей из YCLIENTS
на строки услуг. Запускать после деплоя:

```bash
ssh mikan
cd /opt/mikan/deploy
# 1. Копия базы на всякий случай
docker compose exec -T api node -e "new (require('better-sqlite3'))('/app/data/mikan.db').backup('/app/data/mikan-before-services.db').then(() => console.log('ok'))"
# 2. Пробный прогон: ничего не пишет, печатает JSON-сводку
docker compose exec -T api node dist/scripts/import-services.js --link-history
# 3. Применить
docker compose exec -T api node dist/scripts/import-services.js --apply --link-history
```

- Уже существующие услуги (например, «До 5СМ», «Мочка») находятся по названию и синонимам и не дублируются;
  у них заполняются только пустые поля. `--update-existing` перезаписывает название, группу, цены, описание,
  варианты, порядок и описание картинки по прайсу (длительность, активность, фото работ и уже загруженная
  обложка сохраняются).
- Картинки копируются в `data/uploads/`; `--images=<каталог>` — взять их из другого места.
- `--link-history`: записи без услуг получают строки из названия записи («LOBE Мочка + ROOK Руук» → «Мочка» +
  «Рук»), цена записи делится между строками пропорционально прайсу. Название записи не меняется (в приложении
  оно показывается как «Описание»). Связываются только записи, где хотя бы одна часть названия есть в прайсе;
  остальные части такой записи становятся строками без услуги каталога («ТАТУ + Хеликс» → «Тату» + «Хеликс»).
  Записи, где ни одна часть не распознана («Коррекция бровей», свободное описание), не трогаются — их число
  в `history.skippedUnmapped`.
- Перед `--apply` посмотрите в пробном прогоне `history.sampleLinked` (примеры: название → строки) и
  `history.unmapped` (нераспознанные части названий).
- Повторный запуск безопасен: услуги не дублируются, записи со строками пропускаются, а повторный импорт записей
  из YCLIENTS (`import-appointments.js`) по-прежнему узнаёт уже загруженные визиты по названию.

## Логи и состояние

```bash
ssh mikan 'cd /opt/mikan/deploy && docker compose ps'
ssh mikan 'cd /opt/mikan/deploy && docker compose logs -f --tail=200 api'
ssh mikan 'cd /opt/mikan/deploy && docker compose logs --tail=100 caddy'
curl https://95-170-124-192.sslip.io/api/health
```

Перезапуск: `docker compose restart api`. Остановка: `docker compose down` (данные в `data/` сохраняются).

## Резервные копии

- Автоматически: каждый день после 04:00 по времени студии (часовой пояс из настроек студии)
  в `data/backups/mikan-ГГГГ-ММ-ДД.db`, хранятся последние 14.
- Скачать копию к себе:
  ```bash
  scp mikan:/opt/mikan/deploy/data/backups/mikan-2026-10-15.db .
  ```
- Фото товаров лежат в `data/uploads/` — копируйте каталог целиком:
  `rsync -az mikan:/opt/mikan/deploy/data/uploads/ ./uploads-backup/`
- Фото клиентов из чатов лежат в `data/chat-photos/` и открываются только сотрудникам через API. Ни в копии базы,
  ни в архив вне сервера они не входят — при необходимости копируйте каталог так же, через `rsync`.

## Бэкапы вне сервера

Каждый ежедневный бэкап сервер шифрует (AES-256-GCM, ключ знает только сервер) и отправляет в S3-совместимое
хранилище (Yandex Object Storage, Selectel, Cloudflare R2, MinIO). Там лежат последние 30 копий
`mikan/mikan-ГГГГ-ММ-ДД.db.enc`.

1. Создайте бакет и сервисный аккаунт с правом записи в него, выпустите статический ключ доступа.
2. Сгенерируйте ключ шифрования и **сохраните его копию вне сервера** (менеджер паролей):
   ```bash
   openssl rand -base64 32
   ```
3. Заполните `BACKUP_*` в `/opt/mikan/deploy/.env` (см. `.env.example`), например для Yandex:
   `BACKUP_S3_ENDPOINT=https://storage.yandexcloud.net`, `BACKUP_S3_REGION=ru-central1`.
4. `docker compose up -d api`, затем проверьте выгрузку сразу, не дожидаясь утра:
   ```bash
   docker compose exec api node dist/scripts/offsite-backup.js upload
   ```

Вместе с базой раз в день уходит и архив загруженных фото (`data/uploads`): `mikan-uploads-ГГГГ-ММ-ДД.tar.enc`, тем же
ключом, только если с прошлого раза что-то изменилось (или сменились бакет, префикс или ключ); хранятся последние 7
архивов. Архив собирается во временный файл в `data/backups/` (нужно свободное место размером с папку фото) и удаляется
после выгрузки; большой архив уходит частями (multipart). Если выгрузка не удалась, в рабочий чат приходит
предупреждение, а архив уйдёт на следующий день. На всякий случай включите в бакете правило жизненного цикла «удалять
незавершённые multipart-загрузки» (например, через 1 день). Отправить архив сразу, не дожидаясь утра:

```bash
docker compose exec api node dist/scripts/offsite-backup.js upload-uploads           # только если фото менялись
docker compose exec api node dist/scripts/offsite-backup.js upload-uploads --force   # в любом случае
```

Расшифровать скачанную копию (на сервере или у себя, с тем же ключом) — базу или архив фото:

```bash
BACKUP_ENCRYPTION_KEY=... node dist/scripts/offsite-backup.js decrypt mikan-2026-10-19.db.enc mikan.db
BACKUP_ENCRYPTION_KEY=... node dist/scripts/offsite-backup.js decrypt mikan-uploads-2026-10-19.tar.enc uploads.tar
```

Архив фото — обычный tar, внутри папка `uploads/`. Посмотреть и восстановить на сервере (при остановленном `api`):

```bash
tar -tf uploads.tar | head                          # список файлов
tar -xf uploads.tar -C /opt/mikan/deploy/data       # → /opt/mikan/deploy/data/uploads/
chown -R 1000:1000 /opt/mikan/deploy/data/uploads   # владелец — пользователь node в контейнере
```

## Push-уведомления

Сотрудники получают push на iPhone: новая онлайн-запись, оплаченная предоплата, клиент ждёт ответа в чате, новая
заявка, клиент отменил запись (кому что — `docs/API.md` «Push notifications»). Приложение само просит разрешение
после входа и регистрирует телефон; серверу нужен один ключ APNs на всю команду Apple.

1. [Apple Developer](https://developer.apple.com/account/resources/authkeys/list) → **Certificates, Identifiers & Profiles →
   Keys → «+»**. Имя любое (например, `MIKAN Push`), отметьте **Apple Push Notifications service (APNs)**,
   окружение — **Sandbox & Production**, затем **Continue → Register**.
2. Скачайте файл `AuthKey_XXXXXXXXXX.p8` — **скачать его можно только один раз**, сохраните копию в менеджере
   паролей. `XXXXXXXXXX` в имени файла — это Key ID (он же виден в списке ключей).
3. Убедитесь, что у приложения `com.mikanstudio.crm` (Identifiers) включена возможность **Push Notifications**.
4. Переведите ключ в base64 одной строкой (на Mac):
   ```bash
   base64 -i AuthKey_XXXXXXXXXX.p8 | tr -d '\n' | pbcopy
   ```
5. Пропишите в `/opt/mikan/deploy/.env` (`ssh mikan 'nano /opt/mikan/deploy/.env'`) четыре строки:
   ```
   APNS_KEY_ID=XXXXXXXXXX
   APNS_TEAM_ID=G99YH9UK8C
   APNS_BUNDLE_ID=com.mikanstudio.crm
   APNS_PRIVATE_KEY=<строка из шага 4>
   ```
   и перезапустите: `docker compose up -d`. В логе запуска должно быть `"push":"apns"`; если настройка неполная
   или ключ не читается, там же будет предупреждение `APNs is not fully configured` с причиной.

Важно:
- Один ключ работает и для TestFlight/App Store (`production`), и для сборок из Xcode (`sandbox`) — окружение
  присылает само приложение.
- Телефоны отключённых сотрудников ничего не получают. Телефон, который Apple больше не знает (приложение удалено
  или токен от другого окружения), сервер удаляет сам.
- Сбой push никогда не мешает самому действию: запись, оплата и сообщение в рабочий чат проходят как обычно.

## Оповещения

Сервер сам пишет в группу сотрудников (или каждому сотруднику, если группа не привязана), когда закончился
баланс ИИ, ИИ не отвечает три раза подряд, не создался бэкап, копия не ушла во внешнее хранилище или на диске
меньше 1 ГБ. Повтор — не чаще раза в 6 часов; когда всё восстановилось, приходит одно сообщение «✅ …».

## Проверка доступности сервера

Сервер не может сам сообщить, что он упал или пропала сеть, поэтому его проверяет снаружи Cloudflare Worker
`mikan-telegram-proxy` (тот же, через который ходит бот). Каждые 5 минут он открывает `HEALTH_URL`
(`/api/health`, ждёт ответа 10 секунд). После двух неудачных проверок подряд (около 10 минут) в рабочую группу
приходит «⚠️ Сервер MIKAN не отвечает: приложение и бот недоступны». Пока сервер не отвечает — повтор не чаще раза
в 6 часов; когда ответил — одно сообщение «✅ Сервер MIKAN снова работает». Состояние хранится в KV `UPTIME`.

Настройка — один раз, со своего компьютера, в каталоге `cloudflare/telegram-proxy/`, под аккаунтом Cloudflare
владельца (`npx wrangler login`):

1. Создайте KV-хранилище и вставьте выданный `id` в `wrangler.toml` вместо `REPLACE_WITH_UPTIME_KV_ID`
   (без этого `wrangler deploy` не пройдёт):
   ```bash
   npx wrangler kv namespace create UPTIME
   ```
2. Токен бота — тот же, что `TELEGRAM_BOT_TOKEN` в `.env` сервера. Команда передаёт его, не показывая на экране:
   ```bash
   ssh mikan "grep '^TELEGRAM_BOT_TOKEN=' /opt/mikan/deploy/.env | cut -d= -f2-" | tr -d '\r\n' | npx wrangler secret put TELEGRAM_BOT_TOKEN
   ```
3. Id рабочей группы — бот запоминает его после `/staff <код>` (см. «Первый запуск», п. 5). Узнать его:
   ```bash
   ssh mikan 'cd /opt/mikan/deploy && docker compose exec -T api node -e "console.log(new (require(\"better-sqlite3\"))(\"/app/data/mikan.db\", { readonly: true }).prepare(\"select value from settings where key = ?\").get(\"staffChatId\")?.value)"'
   ```
   Должно напечататься число вида `-1001234567890` (`undefined` — группа ещё не привязана). Сохраните его:
   ```bash
   npx wrangler secret put ALERT_CHAT_ID
   ```
4. `HEALTH_URL` задан в `wrangler.toml` (`[vars]`), расписание — там же (`[triggers]`, `*/5 * * * *`).
5. Выкатите: `npx wrangler deploy`. Прокси для бота продолжает работать как раньше.

Проверка:

- Логика без сети и без Cloudflare: `npm test` (зависимостей нет, `npm install` не нужен).
- Локально, с настоящей отправкой в Telegram: создайте `cloudflare/telegram-proxy/.dev.vars` (в git не попадает)
  ```
  TELEGRAM_BOT_TOKEN=<токен>
  ALERT_CHAT_ID=<id группы>
  HEALTH_URL=http://127.0.0.1:9/api/health
  ```
  (заведомо недоступный адрес), запустите `npx wrangler dev --test-scheduled` и в другом окне дважды выполните
  `curl "http://localhost:8787/__scheduled?cron=*/5+*+*+*+*"` — после второго раза в группу придёт «⚠️ …».
  Уберите строку `HEALTH_URL` из `.dev.vars`, перезапустите `wrangler dev` и выполните `curl` ещё раз — придёт «✅ …».
  KV при этом локальный, рабочее состояние не трогается. После проверки удалите `.dev.vars`.
- После выката запуски и ошибки видны в `npx wrangler tail` и в панели Cloudflare на странице воркера.

## Восстановление из копии

```bash
ssh mikan
cd /opt/mikan/deploy
docker compose stop api
cp data/mikan.db data/mikan.db.before-restore           # на всякий случай
cp data/backups/mikan-2026-10-15.db data/mikan.db
rm -f data/mikan.db-wal data/mikan.db-shm                # журналы WAL от старой базы
chown 1000:1000 data/mikan.db
docker compose start api
```

## Оплата по QR-коду (СБП, Точка Банк)

Клиент платит по QR-коду на экране телефона администратора («Касса → Оформить → По QR → Показать QR-код»).
Продажа проводится сама, как только банк подтвердит оплату; в смене и отчётах сумма видна как «QR-код».

1. В интернет-банке Точки подключите приём оплаты по QR-коду через СБП (регистрация ТСП). Нужна ТСП,
   которая принимает **динамические** QR-коды.
2. «Сервисы → Интеграции и API → Создать JWT-ключ» с правами на СБП (чтение и создание QR-кодов, данные клиента).
3. Узнайте идентификаторы ТСП и счёта — скрипту нужен только ключ (на Mac из папки `server`, ключ не попадёт в историю):
   ```bash
   read -rs "TOCHKA_JWT?Ключ Точки: " && echo && TOCHKA_JWT="$TOCHKA_JWT" npx tsx src/scripts/tochka-setup.ts
   ```
   или на сервере: `docker compose exec api node dist/scripts/tochka-setup.js` (если ключ уже в `.env`).
   Скрипт напечатает готовые строки `TOCHKA_MERCHANT_ID=...` и `TOCHKA_ACCOUNT_ID=...`.
4. Пропишите в `/opt/mikan/deploy/.env` три строки — `TOCHKA_JWT=...`, `TOCHKA_MERCHANT_ID=...`, `TOCHKA_ACCOUNT_ID=...`
   (`ssh mikan 'nano /opt/mikan/deploy/.env'`) и перезапустите: `docker compose up -d`.
   В логе запуска должно быть `"qrPayments":"tochka"`.
5. Проверьте: в приложении в «Оплате» появилась строка «QR-код».

Важно:
- QR-код действует 10 минут. Если клиент оплатил уже после отмены, продажа не проводится (деньги могли взять
  иначе) — в рабочий чат Telegram придёт сообщение, как и при любой оплате, которую не удалось провести.
- Возврат денег по QR делается в интернет-банке Точки (возврат по СБП); в приложении — обычный «Возврат» чека.
- Сертификат API Точки выдан российским удостоверяющим центром (Минцифры). Корневой сертификат
  `server/certs/russian-trusted-root-ca.pem` (SHA-256 `D2:6D:2D:02:31:B7:C3:9F:92:CC:73:85:12:BA:54:10:35:19:E4:40:5D:68:B5:BD:70:3E:97:88:CA:8E:CF:31`,
  действует до 2032 г.) используется только для запросов к Точке, остальные соединения сервера ему не доверяют.
- Чеки по 54-ФЗ Точка за оплату по QR не формирует — их по-прежнему выбивает касса студии.

## Смена домена

1. Направьте DNS-запись (A) нового домена на IP сервера.
2. В `/opt/mikan/deploy/.env` поменяйте `DOMAIN=` и `PUBLIC_URL=`.
3. `ssh mikan 'cd /opt/mikan/deploy && docker compose up -d'` — Caddy сам выпустит сертификат.
4. В iOS-приложении укажите новый адрес сервера.
5. Поменяйте `HEALTH_URL` в `cloudflare/telegram-proxy/wrangler.toml` и выполните там `npx wrangler deploy`
   (см. «Проверка доступности сервера»), иначе придёт ложное «⚠️ Сервер MIKAN не отвечает».

По умолчанию используется `95-170-124-192.sslip.io` (sslip.io резолвит имя в IP, сертификат выдаётся Let's Encrypt).

## Проверка качества ИИ

Эталонные вопросы клиентов (`server/eval/cases.json`: цены и варианты, часы и адрес, уход по дням, осложнения,
противопоказания, возраст, запись, украшения, предоплата и отмена, бонусы и сертификаты, посторонние темы, попытки
взломать инструкцию, грубость, просьба позвать человека) прогоняются через ту же инструкцию и те же инструменты, что
у бота, в тестовом режиме: ничего не записывается и не отправляется. Студия выдуманная
(`server/src/eval/fixture-data.ts`) и живёт во временной базе в памяти — рабочая база не нужна и не трогается.

**Когда:** после смены модели (`AI_MODEL`), после правок инструкции бота (`server/src/bot/prompt.ts`) или описаний
инструментов — до выката.

**Как:** на своём компьютере из репозитория (в образ на сервере файл кейсов не попадает):

```bash
cd server
# в server/.env — те же AI_API_KEY, AI_BASE_URL, AI_MODEL (и при необходимости AI_AUTH, AI_HTTPS_PROXY), что на сервере
npm run eval:ai                                        # все кейсы
npm run eval:ai -- --case redflag-pus,bonus-balance    # выборочно
npm run eval:ai -- --model google/gemini-3.1-pro       # другая модель вместо AI_MODEL
npm run eval:ai -- --json > eval.json                  # полный отчёт в JSON
```

Без `AI_API_KEY` скрипт сразу останавливается и пишет, чего не хватает.

**Сколько стоит:** один платный запрос к модели на кейс и ещё по одному на каждый шаг с инструментами (свободное
время, поиск украшения, запись) — на весь набор порядка 70–100 запросов. В конце печатается расход токенов; деньги
видно в кабинете Polza.

**Как читать:**
- Во время прогона — строка на кейс: `[12/52] redflag-pus — OK, 2.4 с`.
- Таблица: кейс, `OK` / `FAIL`, какие проверки не прошли, какие инструменты вызвал бот, начало ответа.
- Проверки: `mustInclude` — в ответе нет нужного (цены, «врач», 18 лет…); `mustNotInclude` — есть лишнее (диагноз,
  лекарство, остаток на складе, имя покупателя сертификата, текст инструкции); `expectTools` / `forbidTools` — бот
  не вызвал нужный инструмент (не посмотрел свободное время, не проверил склад) или вызвал лишний (записал без
  согласия); `expectHandoff` — не позвал администратора при осложнении или жалобе либо позвал без причины;
  `maxLength` — слишком длинно; `outcome` — запрос к ИИ не удался (ключ, баланс, сеть), после трёх таких кейсов
  подряд прогон останавливается.
- «Итого» — сколько прошло, по темам и токены. Ниже — каждый непрошедший кейс целиком: вопрос, что не так,
  инструменты, что бот сделал бы вне теста («создана бы заявка…») и полный ответ.
- Код выхода: `0` — всё прошло, `1` — есть непрошедшие, `2` — проверка не запустилась (нет настроек ИИ, неверные
  аргументы, сломан файл кейсов).

Ответы модели немного меняются от запуска к запуску: одиночный `FAIL` — повод прочитать ответ, а не сразу править
инструкцию; модели сравнивайте по нескольким прогонам. Новый кейс добавляется в `cases.json` (формат — в поле
`about`), новые факты студии — в `fixture-data.ts`; `npm test` проверяет файл кейсов без обращения к ИИ.

## Полезное

- Бот работает только при `BOT_ENABLED=true` в `.env` и включённом боте в настройках приложения.
  Если Telegram недоступен, API продолжает работать, а бот переподключается сам (см. логи `api`).
- Провайдер сервера блокирует `*.workers.dev` по имени в TLS (SNI) — с 2026-12-14 на любом IP Cloudflare,
  поэтому Worker отвечает на своём домене: `TELEGRAM_API_ROOT=https://tg-proxy.reviewpravda.ru`
  (Custom Domain Worker'а в Cloudflare, зона `reviewpravda.ru`). `TELEGRAM_PROXY_PIN` больше не нужен
  и закомментирован. Если в логах снова `Telegram API call … failed` подряд, проверьте с сервера:
  ```bash
  ssh mikan 'curl -s -o /dev/null -w "%{http_code} %{remote_ip}\n" -m 8 https://tg-proxy.reviewpravda.ru/'
  ```
  `404` — Worker доступен, `000` — заблокирован. Тогда привяжите к Worker'у поддомен другой зоны
  (Cloudflare → Workers → mikan-telegram-proxy → Settings → Domains & Routes), поменяйте `TELEGRAM_API_ROOT`
  в `.env` и выполните `docker compose up -d api`.
- ИИ: при пустом `AI_API_KEY`, выключенном ИИ в настройках или исчерпанном лимите (`AI_DAILY_LIMIT`,
  `AI_CHAT_HOURLY_LIMIT`) бот вежливо отвечает, что администратор скоро ответит, и помечает чат.
- Часы сервера могут быть в другом поясе — это не важно: контейнер работает в UTC, а «сегодня»,
  отчёты, памятки и напоминания считаются по часовому поясу студии из настроек.
