# MAIA — RUNTIME
Обновлён: 2026-12-26
Обновляет: КОНЦЕПТ после аудита / УЧ после значимой сессии
 
⚠️ Полная картина расхождений документ/реальность за 2026-07 →
AUDIT_2026-07.md (историческая точка, не отражает состояние после
22.09). Полная картина находок и устранённых дефектов АУДИТА
ФАНТОМОВ → AUDIT_2026-09-ФАНТОМЫ.md. Этот документ отражает
состояние после цикла восстановления скоринга (09.09-14.09.2026),
вектора "Обнуление" (19.09.2026), замены S2→OpenAlex (21-22.09),
АУДИТА ФАНТОМОВ 2026-09 (24.09-02.10), запуска постоянного
enrichment (07-12.10) и инвентаризации хоста (13.10).
 
---
 
## ИНФРАСТРУКТУРА
 
Host:       Ubuntu 24.04.4 LTS · hostname: nova · ядро 6.8.0-146
Dual boot:  Windows/Ubuntu — ПК он же рабочая машина Архитектора
            (собственная сборка), регулярно переключается между
            ОС и выключается; блэкауты. Рестарты и простои
            хоста — рутинная ситуация, не исключение. Круглосуточная
            работа невозможна, Архитектор обеспечивает большую часть
            суток и берёт на себя увеличение времени работы.
Docker:     29.5.3 (проверено 13.10; ранее было записано 29.4.2)
Claude Code: недоступен — Free план (см. DECISIONS.md: ИНСТРУМЕНТЫ)
АДМ и АРХИВАТОР с 02.12 работают в Google AI Studio (Gemini).
 
### Железо (инвентаризация 13.10, РЧ26\16, по факту)
CPU:     Intel i5-11400F, 12 потоков, 2.6 ГГц (до 4.4), L3 12 MiB
RAM:     2x8 GB DDR4 2400, оба слота заняты, максимум платы 32 GB,
         ECC нет. Доступно ~9.5 GB при нагрузке MAIA.
Плата:   ASUS PRIME H510M-A, BIOS 1601 от 07.05.2022
GPU:     AMD Navi 10 (класс RX 5600 XT/5700). MAIA не использует.
Сеть:    eno1 1000 Mb/s, Wi-Fi не виден
БП:      не измерено
Диски:
  sdb  WDC WD10EZEX 931,5 GB HDD (ROTA=1) — загрузчик, /boot, LVM;
       корень 100G ext4 (занято 56G, свободно 37G), в VG свободно
       ~828 GB. ⚠️ ТОМА DOCKER (/var/lib/docker), Postgres, n8n И
       БЭКАПЫ (~1,3 GB) ЛЕЖАТ НА ЭТОМ ЖЕ HDD.
  sda  Kingston SA400 447 GB SSD, NTFS, /mnt/shared (276G занято)
  nvme0n1 Netac 232,9 GB, NTFS, Windows, не смонтирован
BootOrder 0003,0000,0001,0002,0004, timeout 1 с; какая запись —
Ubuntu, какая — Windows: не определено.
Обновления: 100 пакетов не применены, перезагрузка не требуется;
unattended-upgrades enabled/inactive.
 
### Питание и сон
Targets sleep/suspend/hibernate/hybrid-sleep: static (НЕ masked).
logind: переопределений нет.
GNOME пользователя: sleep-inactive-ac-type='nothing'.
⚠️ GDM (экран входа): sleep-inactive-ac-type='suspend', таймаут не
измерен. Формулировка "сон отключён" верна только для сессии
пользователя, не для экрана входа. Suspend (deep) зафиксирован
07.10 04:31, 08.10 04:28, 09.10 02:46 (дважды).
BIOS "Restore AC Power Loss": не измерено, нужен вход в BIOS
(Advanced → APM Configuration).
ИБП: upower видит только DisplayDevice, nut не установлен — ИБП
нет или не виден системе.

Suspend (S3): процессор остановлен, контейнеры, n8n и таймеры не
работают. Заставить MAIA работать в ожидании нельзя: это свойство
режима, а не настройка. Рабочий путь — не уходить в suspend вовсе
(пункт Б вектора "закрепление хоста", DECISIONS.md).
Основание: ответ прежнего КОНЦЕПТ Архитектору, приложение №1 к
handoff, п. 1.2; подтверждено Архитектором.
Дата записи: 2026-10-17
 
### История простоев (journalctl, глубина с 28.09, ~15 суток)
Журнал персистентный (564 MB). 35 загрузок; 24 из 34 завершились
штатно, 10 из 34 — без записи shutdown/reboot. Интервалы простоя
7-28 ч (напр. 03.10 14:31 → 04.10 18:15). Минимум три причины:
suspend на экране входа, переход в Windows, потеря питания/зависание;
доли разделить нельзя. Аптайм в % не вычислялся. Журнал глубже 28.09
не измерен.
Темп enrichment как следствие: 25-43 запуска/сутки вместо 96.
 
### Устойчивость к жёсткому выключению
Postgres 15.17: fsync=on, synchronous_commit=on, full_page_writes=on,
wal_sync_method=fdatasync, checkpoint_timeout=300,
⚠️ data_checksums=off. 4 recovery после unclean shutdown (10.10
21:51, 11.10 12:10, 12.10 13:54, 12.10 19:10 UTC), все завершены
(redo done); совпадений по PANIC / invalid checkpoint / could not
locate a valid checkpoint / invalid page / checksum — 0. Ошибок
ext4/NTFS/I/O за текущую загрузку нет.
Unsafe shutdowns по SMART: sdb 1610 (Power-Off_Retract), sda 1422,
nvme 830 — согласуются с частыми жёсткими остановами.
 
### SMART (13.10, smartmontools 7.4 — единственный пакет,
установленный в ходе инвентаризации)
Все три диска PASSED, короткие тесты не запускались.
sdb WD10EZEX (корень, Docker, Postgres, бэкапы): Reallocated 0,
Pending 0, Offline_Uncorrectable 0, Power_On_Hours 58510,
Power_Cycle_Count 5121, UDMA_CRC_Error_Count 1332 (VALUE 200,
WORST 001, THRESH 0), ATA Error Count 13 (последние 5 — на 17113 h,
~41397 ч назад, новых нет), температура 30. Self-tests: none logged.
⚠️ Внимание только sdb: динамика CRC и ATA-ошибок по одному снимку
не определима. Повторный снимок выполнен 18.10 (см. ниже).
sda Kingston: No Errors Logged, SSD_Life_Left 76, Power_On_Hours
34041, SATA_Phy_Error_Count 31.
nvme Netac: Critical Warning 0x00, Percentage Used 18%, Available
Spare 100%, Media errors 0, Power On Hours 12257. Self-test log:
"Invalid Field in Command", не измерено.
smartd: is-enabled=enabled при логе установки "not starting" — не
расследовалось.

### SMART sdb — снимок 18.10 (база 13.10)
PASSED. Reallocated, Pending, Offline_Uncorrectable — 0. UDMA_CRC
1332 и ATA Error Count 13 без изменений. Power_On_Hours 58570
(+60), Power_Cycle_Count 5139 (+18), Power-Off_Retract 1621 (+11),
температура 31. Short self-test «Completed without error» на 58570 ч.
 
### Профиль нагрузки MAIA (13.10)
6 активных контейнеров: <1% одного ядра, ~705 MiB RAM (n8n 385,
nc_glances 108, core 79, db 78, forwarder 54, sentinel 2). Хост: load
avg 0,57/0,69/0,56, idle 92-99%, iowait 0%; занято 3,9 из 15 GiB.
БД maia_memory 45 MB, том Postgres 104 MB, том n8n 3,15 GB. Образы
Docker 14,18 GB, тома 3,3 GB. Рост за период и пики не измерены.
Вывод: вопрос хоста — устойчивость, не мощность.
 
### Watchdog-автоподъём
Docker restart policy у 4 основных контейнеров (maia-db,
maia-core-v2, maia-forwarder, n8n) — "no". systemd-таймер
maia-watchdog.timer запускает maia-watchdog.service каждые 5 минут
независимо от того, что сам .service формально помечен "disabled"
(disabled = "не стартует сам при загрузке хоста"). При обнаружении
упавшего контейнера watchdog.sh выполняет
`docker compose up -d --no-deps <name>` автоматически.
⚠️ Время восстановления варьируется: случай 22.09 — ~43 секунды на
все 4 контейнера; 29.09-01.10 (4 останова хоста) — в среднем ~8
минут. Расхождение не расследовано. Планировать ~5-10 минут как
типичное время, без гарантии нижней границы.
  cold start (при необходимости ускорить):
  docker start maia-db maia-core-v2 maia-forwarder n8n
 
⚠️ Инцидент 27.09 (закрыт): порча .env (слитая без разделителя
команда nano с переменной POSTGRES_PASSWORD) обрывала watchdog.sh до
любых docker-вызовов. Причина и фикс → DECISIONS.md. Правило: после
любой ручной правки .env — обязательная проверка (`bash -n .env` или
безопасный `source`).
 
### Права на бэкапы (закрыто 2026-10-18)
Состояние: каталоги 700, файлы 600, владелец и группа shaen
(группа docker доступа не имеет). Два бывших root:root файла
(volumes_backup.tar.gz, n8n_data_20260925.tar.gz) теперь
shaen:shaen 600. Потребителей backups/ под другим пользователем
не найдено (systemd, crontab, watchdog, docker-compose,
монтирования контейнеров). Состояние до правки сохранено в
/home/shaen/backups_state_2026-10-18.txt (68 строк). Проверка
find по критерию (каталоги ≠ 700, файлы ≠ 600, владелец/группа
≠ shaen) — пуста.
История: на 13.10 — backups/ 775 shaen:docker, 19 файлов не 600
(migration.sql 755, прочие 664), 2 файла root:root 644.
✅ Копия бэкапов на другом диске выполнена 11.11: архив
/mnt/shared/maia_backups/maia_backups_2026-11-11.tar.gz (1378802807
байт, sha256 7e0a3642ddf8d48ba24b4ea34c737a73665fd00db835a8fa42f3d1f7358fc6fb),
не зашифрован, ручной, расписания нет, повтор — по блоку АДМ.
Тома Docker/Postgres/n8n по-прежнему только на HDD.
 
## КОНТЕЙНЕРЫ
 
Docker показывает 12 контейнеров, 7 активных (docker ps -a, 04.12): nc_glances, maia-core-v2, maia-db, n8n, maia-lab-sentinel, maia-forwarder, portainer; остановлены (Exited, 2 months ago): LibreChat, rag_api, vectordb, chat-mongodb, chat-meilisearch.
 
Активны:
maia-db        — PostgreSQL 15.17 · порт 5432
maia-core-v2   — nc_core.py · порт 8080, ⚠️ публикуется только на
                 127.0.0.1 (закрыт наружу 2026-10-01)
maia-forwarder — forwarder.py · Telegram listener
n8n            — слой сбора и enrichment · порт 5678 · v2.18.7
maia-lab-sentinel — заглушка (tail -f /dev/null), RestartPolicy
                 unless-stopped. РЕШЕНО архивировать вместе с
                 docker-compose.lab.yml (АУДИТ ФАНТОМОВ) — физически
                 не выполнено.
nc_glances     — веб-мониторинг хоста, порт только 127.0.0.1:61208
                 (16.11 закрыт от сети; было 0.0.0.0). Не завязан
                 на MAIA. Создан через docker run, не compose.
                 Команда запуска (16.11, пересоздание):
                   docker run -d --name nc_glances --restart unless-stopped \
                     -p 127.0.0.1:61208:61208 \
                     -v /var/run/docker.sock:/var/run/docker.sock:ro \
                     nicolargo/glances:latest-full glances -w --enable-plugin docker
                 Образ nicolargo/glances:latest-full; restart
                 unless-stopped; томов нет, только docker.sock (ro).
                 Inspect до правки: ~/maia_project/backups/
                 2026-11-16_pre_glances_port/nc_glances_inspect.json,
                 9365 байт, 600, sha256 111021353aae44aa93268e1403d9f7ce8a25f01b4d5f6859ac9317ecbc7f759a.
 
Остановлены (RestartPolicy → no, 2026-10-01, данные в томах
сохранены, судьба томов — отдельное решение):
  LibreChat (НЕСТАБИЛЕН с 14.09 — DNS crash-loop на MongoDB Atlas,
    причина не устранена и не расследована дальше)
  vectordb, rag_api, chat-mongodb, chat-meilisearch (зависимости
    LibreChat)
 
portainer — контейнер СУЩЕСТВУЕТ и работает (docker ps -a 04.12: Up 2 hours, создан 7 months ago); запись «контейнера нет» от 13.10 устарела; назначение не выяснялось.
maia-grafana — удалена (см. DECISIONS.md, 2026-06-14).
 
## ПУТИ
 
project:    /home/shaen/maia_project/
sessions:   /home/shaen/maia/sessions/
nc_core:    /home/shaen/maia/sessions/nc_core.py
forwarder:  /home/shaen/maia/sessions/forwarder.py
docs:       /home/shaen/maia_project/docs/
backups:    /home/shaen/maia_project/backups/
 
✅ ПОДТВЕРЖДЕНО АУДИТОМ ФАНТОМОВ: контейнеры монтируют ТОЛЬКО
/home/shaen/maia/sessions/ (maia-core-v2 → /app, maia-forwarder →
/app/sessions, оба rw). /home/shaen/maia_project/ НЕ монтируется
никуда.
 
⚠️ Git: внешний /home/shaen/maia_project/.git (8 коммитов, БЕЗ
remote) существует отдельно от /home/shaen/maia_project/docs/.git
(6 коммитов, origin = github.com/shaenxxx-commits/maia, зеркалит
только docs/). docs/*.md во внешнем репозитории устарели; рекомендовано
убрать их из индекса внешнего репозитория. Секретов в docs-репо не
найдено.
 
## LLM (OpenRouter)
 
Primary:  nvidia/nemotron-3-ultra-550b-a55b:free (с 2026-10-26)
Fallback: nvidia/nemotron-nano-9b-v2:free

(26.10: в публичном каталоге OpenRouter эта модель не показана;
запрос к ней не делался; используется ли она, не установлено.
В ноде Analyzer одна модель, запасной нет. В nc_core.py Fallback
относится к OpenRouterAgent (/process заблокирован).)
 
free_model_daily_requests = 1000/сутки — подтверждённый факт из API.

Счёт: по слову Архитектора около $6 (28.11); по прежним записям
разовая покупка $10. Зависит ли бесплатный лимит 1000 запросов в
сутки от остатка на счёте — не проверено.
 
✅ ИСПРАВЛЕНО (2026-10-02): default-slug класса OpenRouterAgent в
nc_core.py указывал на мёртвый "openai/gpt-oss-20b:free", fallback-
порядок ставил мёртвые модели первыми. Теперь default →
nvidia/nemotron-3-super-120b-a12b:free, живые модели первыми.

⚠️ Пометка 2026-11-08: запись историческая (2026-10-02). С 2026-10-26 21:21:54 +02:00
primary — nvidia/nemotron-3-ultra-550b-a55b:free (см. ниже «АРХИТЕКТУРА СКОРИНГА»,
подсекция «Простой 20-26.10 и смена модели»). super-120b — в списке мёртвых ниже.

max_tokens поднят с 500 до 1500 (2026-10-02) — reasoning-модель
тратила лимит на рассуждение. Квота считается в запросах, не в
токенах.
 
Мёртвые (не использовать): nvidia/nemotron-3-super-120b-a12b:free
(404 от Nvidia с 20.10; каталог OpenRouter её показывает),
gpt-oss-120b:free, gpt-oss-20b:free, gemma-4-26b-a4b:free,
gemma-4-31b-it:free, gemini-2.5-flash, llama-3.2-3b:free,
mistral-7b:free. Также найден неидентифицированный остаток
Groq-эпохи ("llama-3.1-8b-instant") в коде.
 
N8N_API_KEY не используется nc_core.py — релевантен только для n8n
Public API напрямую. Ротирован дважды: 12.09 и 29.09 — актуально
значение от 29.09.
 
## АРХИТЕКТУРА СКОРИНГА
 
### Простой 20-26.10 и смена модели (26.10)
С 20.10 пошли ошибки OpenRouter: 20.10 — success 4, error 19,
оценок за сутки 78; 21.10 — 43 запуска, оценок 0; 22-24.10
запусков нет (вероятно, ПК выключен; конкретные сутки Архитектором не уточнены); 25.10 error 3,
26.10 error 7. Оценок по updated_at с 21.10 по 26.10 до смены
модели: 0. Ошибка: HTTP 404 на ноде "OpenRouter API", модель
nvidia/nemotron-3-super-120b-a12b:free, provider_name Nvidia,
текст "Function ... Not found for account ...". Воспроизведено
пробным запросом 26.10: super-120b дал 404, ultra-550b дал 200
(ключ, маршрут, аккаунт рабочие); модель при этом в публичном
каталоге OpenRouter (target alive: True). Причина у провайдера
не установлена. Workflow Analyzer не менялся с 2026-10-02
(updatedAt 2026-10-02T10:11:47Z) — правкой не вызван.

Проба замены (read-only, 20 статей, оценены 14-19.10, setseed 0.45,
запросы последовательно): ultra-550b дал валидный JSON 20 из 20,
finish_reason=length 0 из 20, средняя абс. разница с сохранённой
оценкой 1,100 (медиана 1,0), доля ≥ 8 была 55%, стала 45%,
время ответа медиана 19,0 с, максимум 31,5 с. Правило (задано
заранее): разница 1,0-2,0 = «сдвиг», годится с оговоркой,
граница по дате обязательна.

Смена: 2026-10-26 21:21:54 +02:00. Скрипт ~/model_swap.py (sha256
a5b23528dbef8bad72f0e10d9f9569ca5660f16e04e258822d666e21ec32bccf);
первая версия (sha256 39e97b90...13ce, сохранена как
~/model_swap_v1.py.bak) содержала дефект: замена не попадала в тело
PUT; найден на ревью КОНЦЕПТ до запуска, применялась исправленная
версия. Экспорт L3: backups/2026-10-26_pre_model_swap/
wf_analyzer_before_model_swap.json (700/600, литеральных секретов 0).
PUT status 200; versionId f7608825-2ad5-431f-ae6f-37dd2edf4342 →
49b0b812-fd5e-4409-b075-66ddc0acbf78; activeVersionId равен новому
versionId (F11); active True; узлов 7 до и после; OLD=0, NEW=1.
Изменена только строка model в jsonBody ноды "OpenRouter API".

Контроль (первые 5 запусков после смены, 21:30:35-22:30:35 +02:00):
success 5, error 0, score_failed 0, новых оценок 25, из них ≥ 8: 3;
в ответах model nvidia/nemotron-3-ultra-550b-a55b:free, provider
Nvidia. Тело запроса n8n сохраняет только для ошибочных запусков,
подтверждение модели — по ответу. Окно наблюдения ~1 ч 10 мин;
устойчивость за сутки и лимит free-модели не измерены.
Ошибки Analyzer в failures не попадают (I6) — простой не был
замечен сразу.

Срез скоринга на 26.10 (старая модель super-120b, n=6189 оценённых
cs.AI/cs.LG): score ≥ 6 60,4%, ≥ 8 36,7%, ≥ 9 0,3%; pending_review
14 524, из них старше 7 суток 11 695 (старейшая 21.09).

Граница по дате: оценки до 2026-10-26 21:21:54 +02:00 даны
super-120b, после — ultra-550b; старые не пересчитываются. Порог
дайджеста пересматривается после накопления данных на новой модели.

Срез 27.10 (хост поднят около 08:55, срез в 09:34 EET): после
смены модели оценено 40 статей (26.10: 30, из них score ≥ 8: 3;
27.10: 10, ≥ 8: 0), score_failed 0; доля ≥ 8 на n=40 равна 7,5%
(в пробе 45%, на старой модели по истории 36,7%); причина
разницы не установлена, окно узкое, судить при 300 и более
оценках.

Срез на новой модели до 30.10 (источник: передача КОНЦЕПТ
2026-11-04): оценено 385, успешных 373 (relevant 195,
irrelevant 178), score_failed 12; доля score ≥ 8 — 16,4%,
≥ 9 — 0,8%; ≥ 8 у cs.AI 55 из 258, у cs.LG 6 из 115. Причина
перекоса cs.AI/cs.LG не установлена.

Analyzer (легаси-имя "MAIA DeepSeek Analyzer v3.0" — реально
вызывает OpenRouter напрямую, пишет в PostgreSQL) — 10 узлов
(7 после вырезания фантомов 2026-10-01, +3 журнальных узла I6
применены 2026-10-28; versionId e3f8dd52-5b3b-4008-bb05-61da5b0b8928,
active True). 5 fetch-веток и IF relevant — структурные фантомы
эпохи tg-001, вырезаны 2026-10-01.
 
⚠️ Переименование workflow признано безопасным (0 вхождений имени как
зависимости в проверенных местах), но SQLite n8n и
~/.config/systemd/user не проверены до конца. Не выполнено, решение
за Архитектором.
 
nc_core.py используется только как источник промпта
(GET /scoring_prompt). /process существует в коде, заблокирован (503).
 
Скоринг пишется в поле status. Значения: pending_review, irrelevant,
relevant, processed, и (с 2026-10-02) отдельный статус для строк, где
LLM-ответ не парсится после исчерпания попыток (не искажает статистику
релевантности).
 
### Срез 17-26.11
Analyzer 2:1:2 сохраняется каждый день (±1 из-за score_failed).
Запусков success по суткам 17–26.11: 26, 26, 10, 51, 25, 20, 4,
26, 26, 2; error 0; crashed 2 (18.11 и 21.11; статус «crashed» в
API, execution прерван, ноды нет). score_failed за период: 5
строк (18.11, 20.11, 21.11, 24.11, 26.11 — по 1).
pending_review на 26.11: arxiv_cs_ai 11 740, arxiv_cs_lg 14 156,
github_trending 2 492 (newest у arxiv — 25.11 13:00 UTC, у
github — 25.11 19:00 UTC).
Все versionId совпадают с эталоном 16.11 (Analyzer 0842dc06,
Digest db91cbc9, Error Logger 744e03f1, Pulse 93dc2c77, cs.AI
5a9a095a, cs.LG 1780c6f8, GitHub 034703bc, OpenAlex Enrich
0478e0ec; MAIA Map, OpenAlex TEST-FAIL, TEST error source,
CoinGecko, HackerNews — active=False). Новых workflow нет.

### Срез 27.11-04.12 (04.12.2026, АДМ, только чтение)
Хост: date 04.12 03:52 EET, uptime 1:49. Диски: / 98G, занято 58G, свободно 36G (63%); /mnt/shared 448G, занято 269G, свободно 180G (60%). maia-map.service active (running) с 02:05 EET; maia-watchdog.timer active (waiting).
Workflow (n8n API GET): 13 всего, 8 active=True, 5 active=False (MAIA Map, OpenAlex TEST-FAIL, TEST error source, CoinGecko, HackerNews), новых нет. versionId = activeVersionId у всех активных; совпадают с эталоном 16.11 (Pulse 93dc2c77, Digest db91cbc9, cs.AI 5a9a095a, cs.LG 1780c6f8, GitHub 034703bc, Error Logger 744e03f1, OpenAlex Enrich 0478e0ec), кроме Analyzer: a6da61ec-3f78-4fac-9040-fb295c2f99e9 (см. «Очередь Analyzer с 16.11»).
Запуски 26.11-04.12 (API отдаёт глубину до 20-21.11), success/error/crashed: Analyzer по суткам 26.11 9/0/0, 27.11 47/0/0, 28.11 36/0/0, 29.11 21/0/0, 30.11 19/0/1, 01.12 11/0/0, 02.12 25/0/0, 03.12 23/0/0, 04.12 12/0/1. Сборщики (cs.AI, cs.LG, GitHub одинаково): 27.11 6, 28.11 5, 29.11 2, 30.11 2, 02.12 2, 03.12 3, 04.12 2, ошибок 0, запусков за 26.11 и 01.12 нет (время работы хоста плавает, причина не устанавливалась). Digest и Pulse: запуски каждые сутки, error 0. OpenAlex Enrich: каждые сутки, error 0.
failures: 44 строки, max id 65 (id 62 отсутствует). После 26.11: id 61 (02.12 03:15, analyzer_openrouter, 503), id 63 и 65 (03.12 22:48 и 23:03, analyzer_parse, «Body error: The operation was aborted»), id 64 (03.12 22:48, analyzer_openrouter, 400). Ошибок сборщиков и OpenAlex Enrich после 26.11 нет.
pulse_log: последняя строка id 28, d 2026-12-03, sent. digest_log: выпуски top по 15 sent каждый день 26.11-03.12; 30.11 дополнительно probe, 5 sent.
incoming_messages, pending_review на 04.12: arxiv_cs_ai 13565 (max received_at 03.12 15:00 UTC; всего строк 18808), arxiv_cs_lg 15979 (03.12 15:00 UTC; 20111), github_trending 2414 (04.12 01:00 UTC; 3431), cointelegraph 246, одна запись с source вида числового chat_id (длина 14, received_at 25.11), в документах ранее не описана.
Git docs/: HEAD = origin/main = 63858c4, status пуст.

### "1 из 5" — исправлено (2026-10-01/02)
Parse and Build SQL теперь обрабатывает все 5 items батча.
 
### Квота — перенастроена (2026-10-02)
Cron-узел "30sec" фактически срабатывал раз в минуту (потолок 7200
вызовов/сутки против лимита 1000). Интервал 900 с → 480 вызовов/сутки
(48% лимита). Узел не переименован намеренно.
 
### Старые pending_review — решение принято, не реализовано
Приток (700-2900/сутки) структурно превышает бюджет Analyzer
(480/сутки). Очередь DESC расставляет приоритет — старые записи
сознательно не оцениваются (I5). Техническая мера (статус
"archived_unscored" для pending_review старше N дней, явный UPDATE по
id) — не реализована.

### I6 в Analyzer — применён 2026-10-28
Активный PUT 28.10: workflow wLhFlkvOR4skwPQo, 10 узлов (7 после
вырезания фантомов 2026-10-01, +3 журнальных), versionId
e3f8dd52-5b3b-4008-bb05-61da5b0b8928, active True.
⚠️ 16.11 versionId изменён (см. «Очередь Analyzer с 16.11»);
e3f8dd52-... — история.
Контроль по executions: пары «запуск журнального узла → строка
failures» — 27745→id 16, 27768→id 17. Вердикт: РАБОТАЕТ.
Ограничение: ON CONFLICT по action_hash (provider+код+текст+час)
схлопывает повторы в одном часе; failures показывает события, а не
число потерянных статей.
Ветка Format node error (ошибка узла OpenRouter) в бою не
срабатывала.

### Очередь Analyzer с 16.11
Запрос «PG Read pending» заменён: 3 подзапроса UNION ALL (LIMIT 2,
1, 2; сортировка received_at DESC; cs.AI = source IN
('arxiv_cs_ai','arxiv'), cs.LG = ('arxiv_cs_lg','arxiv_lg')).
На запуск: 2 cs.AI + 1 cs.LG + 2 GitHub. Запросов к модели
по-прежнему 5 на запуск (F12 соблюдён). До замены было: 5 записей
на запуск, приоритет arXiv/hackernews; GitHub не получал оценок.
Два PUT через Python (L7), каждый с L3-экспортом и проверкой F11:
  1) 15.11 3 arXiv + 2 GitHub: e3f8dd52 → a850f62a;
  2) 16.11 2 cs.AI + 1 cs.LG + 2 GitHub (cs.AI голодал, все слоты
     занимал cs.LG): a850f62a → 0842dc06-6105-4fa3-9bc9-9a42a44df43a.
Итог: versionId = activeVersionId = 0842dc06-..., active=True.
⚠️ 29.11 (updatedAt 2026-11-29T16:07:49Z) versionId Analyzer изменён на a6da61ec-3f78-4fac-9040-fb295c2f99e9 (active=True, activeVersionId равен ему). [СО СЛОВ Архитектора] он перетащил узел в окне n8n и подтвердил публикацию; логика не менялась. Командой (сравнением с копией) не проверено; запусков с error нет.
Запуск 28804 (15.11 22:45 UTC): 5 записей, 2/1/2. НЕ измерено:
соотношение на 3+ запусках; поведение при опустошении пула.
Скрипты: ~/analyzer_queue_split.py (sha256
6021a3ee67cbf0a8a1b4b6539e2b5593c1558e07fd560b86a9fb52ed71a9c832,
144 / 6539) и ~/analyzer_queue_split2.py (sha256
c5dbc85d30d2664464dcffb37d6170a2a25a9e3b78f3432baf7ddeb51944e3c0).
L3-экспорт: ~/maia_project/backups/2026-11-15_pre_queue_split/
wf_analyzer_pre_queue_split.json (27001 байт, 600, sha256
3d22df43ba2bbbc151a44bd885712e2b2b1ba484f9246e4928b65ad9787b601d).
Триггер «Cron 30sec»: scheduleTrigger, minutesInterval=15 → не
более 96 запусков/сутки; потолок 480 модельных запросов/сутки.
Факт за 7 суток (MS 466): 167 запусков (≈24/сутки), все success,
≈120 запросов/сутки. Cointelegraph: 184 записи pending_review новый
SQL не читает (прежний тоже не читал).

## N8N — СТАТУС ИСТОЧНИКОВ
 
⚠️ Устарело 16.11: приоритет «PG Read pending» заменён — см.
«АРХИТЕКТУРА СКОРИНГА», подсекция «Очередь Analyzer с 16.11»
(3 подзапроса UNION ALL: 2 cs.AI + 1 cs.LG + 2 GitHub).
 
⚠️ ИЗВЕСТНЫЙ ВОСПРОИЗВОДИМЫЙ БАГ (компенсируется watchdog): hours-
интервальные Schedule Trigger не переустанавливают таймер после cold
start процесса n8n без явного рестарта контейнера. minutes-интервал не
подвержен.
⚠️ РАСХОЖДЕНИЕ (09.10): фактический триггер cs.AI/cs.LG —
hoursInterval=2 (updatedAt cs.AI 29.09, cs.LG 25.09), а не 15 минут,
как ранее записано. GitHub-workflow не смотрелся. Не исправлено.
 
Источники (статус на 2026-10-13):
  arxiv_cs_ai       — активен, штатно. SQL-дефект конкатенации
                       исправлен 29.09, подтверждён 01.10.
  arxiv_cs_lg       — исправлен окончательно 25.09. Реальная причина —
                       LaTeX-конструкции ($\Omega$, $O(n^{-1})$) в
                       абстрактах при pgp.helpers.concat с values=[];
                       исправлено параметризованным запросом.
  github_trending   — активен.
  hackernews        — ВЫКЛЮЧЕН 14.11 (POST /deactivate, active=False;
                       versionId 79ad8376-251a-4202-af25-c52b958861e9,
                       не менялся). Причина: hnrss.org отдаёт 502
                       (30.10–14.11: 66 из 100 сохранённых запусков —
                       «Status code 502» на узле HN RSS; прямой запрос
                       14.11 — HTTP 502). Отказ внешнего сервиса.
                       Источник позже подключается другим путём
                       (прямой интерфейс HackerNews), отдельным
                       решением.
  coingecko         — ОСТАНОВЛЕН (19.09), active=false, не удалён,
                       существует без функции намеренно.
  cointelegraph     — работает через forwarder.py (Telegram).
                       Переносится на Шаг 3 плана перестройки.
 
### Workflow «MAIA OpenAlex Enrich» (id 0LUeTcl1JKG0Y3i6)
Создан 2026-10-08 через Python (L7), активен, расписание включено
08.10 (ворота В3 подтверждены Архитектором лично).
Ноды: Schedule Trigger (minutes 15) → PG Candidates (LIMIT 100) →
Make Batches (по 25) → OpenAlex (httpRequest 4.2, таймаут 30 с,
onError continueRegularOutput, БЕЗ mailto) → Parse (привязка по doi)
→ PG Insert Entities / PG Insert Failures (json_to_recordset($1::json),
один JSON-параметр через queryReplacement, ON CONFLICT DO NOTHING).
Кандидаты: incoming_messages, arXiv cs.AI/cs.LG, Announce Type = new
(регулярка 'Announce Type: ([a-z-]+)' по raw_text), возраст 7-21 суток
по meta->>'pubDate', строки в paper_entities ещё нет.
⚠️ Сортировка: DESC (свежие вперёд) с 09.10, решение Архитектора
(вариант А); изначально было ASC.
count=0 — не ошибка, ничего не пишется, статья выпадает по возрасту.
Ошибки → failures (provider 'openalex_enrich').
Механика n8n 2.18.7 (postgres v2.5): результат каждого {{...}} в
queryReplacement проходит JSON.parse; валидный JSON уходит одним
параметром, иначе строка режется по запятым; выражение обязано
вернуть строку (JSON.stringify).
versionId на 09.10 22:30: 0478e0ec-12e6-4745-9158-42320c961471,
вероятно после правки DESC (не измерено). История версий через API
недоступна (404). При любой правке workflow — фиксировать versionId
до и после.
Темп: execution 132 за 08.10 00:04Z — 12.10 08:30Z, все success; по
суткам 29 / 43 / 33 / 25 (ожидалось 96). Упирается в простои хоста.
Не измерено: время обработки пакета в n8n, расход кредитов по
заголовкам из n8n, поведение лимита при исчерпании, пакеты >25 DOI.
 
N8N_API_KEY — рабочий (значение от 29.09). n8n Public API: PATCH не
поддерживается (405), рабочий метод — PUT; PUT на активном workflow
публикует сам. Credential: OpenRouter v2, GitHub v2, Postgres.
Variables: HTTP 403. В env контейнера n8n переменных MAIA_* нет.
⚠️ Вывод /credentials содержит личный email владельца (I7) — не
печатать.

### Workflow «MAIA Pulse» (id feO6o5leFOJREydC)
Создан 03.11 скриптом ~/pulse_workflow_create.py v6
(sha256 1ab5e0087582a0cc14d62ed3b20285ed2c5c6f73297d2670065919f69ac6bd58,
363 строки, 20396 байт). Заменён на v8 09.11 (PUT v3, выполнил
Архитектор, exit 0; versionId def4d40c-c5e6-4120-a6ae-b1e64f12a52c →
93dc2c77-aca5-4468-bb87-6c4331bf7d70). 15 узлов, 11 connections.
Ключевое в v8: узел «IF insert ok» между pulse_insert и
telegram_send (условие $json.success equals true; ветка false идёт
в failures pulse без отправки), parse_mode HTML + экранирование
&,<,>, appendAttribution false, onError continueRegularOutput у
pulse_insert, пробел между закрывающими скобками в вложенных
выражениях (} }), чтобы splitExpression не резал по первой паре }}.
Ручной запуск 28177: success, сводка за 2026-11-06 доставлена в
Telegram, в pulse_log одна строка sent, новых failures нет.
Расписание (минуты, интервал 30). active=True подтверждено
командой (MS 455, 15.11; vid=93dc2c77). За 17–26.11 выходил
по расписанию (MS 535; pulse_log sent 24.11 22:00 UTC и
25.11 13:30 UTC). [СО СЛОВ] повторный прогон Архитектора перед
включением — командой не проверен.
Экспорт v6: ~/maia_project/backups/wf_maia_pulse_20261103.json
(16761 байт, права 600, sha256 afa286931595c42251a84d5152ed6adeb505d3807a2e85beead42b4389164351).
Применены: ~/pulse_workflow_create_v8.py (sha256 083cf9a7e49b1360ebb397994d39e3d60fb473fdaed6f58614b639deb4d0b2e9, 407 строк / 23284 байт) и ~/pulse_workflow_update.py v3 (sha256 64847e98cf723012fe3cc317801ac673b98ed3c375e140a0efc9747862913014, 201 строка / 8776 байт). Прежние v7 и PUT v2 заменены, к применению не предназначены (путь ~/pulse_workflow_update.py перезаписан v3). В docstring PUT v3 остались упоминания «v7» (строки 9, 10, 119), только комментарии, поведение не меняют. Резервная копия v6 перед PUT: ~/maia_project/backups/wf_maia_pulse_before_update_20261109T225015.json (16819 байт, права 600).
Причина прошлых ошибок: executions 28099 и 28101 — Bad Request
«can't parse entities» (Markdown по умолчанию, 7 подчёркиваний в
тексте); 28093 — сетевой обрыв соединения, причина обрыва
НЕИЗВЕСТНО. Лечение в v8: parse_mode HTML + экранирование.

### Workflow «MAIA Digest» и таблица digest_log
Создано 10.11. Таблица digest_log: 8 колонок (id serial PK, d date,
article_id integer, kind text default 'top', status text default
'pending', payload jsonb, sent_at timestamptz, created_at timestamptz),
UNIQUE (article_id), CHECK kind IN (top, probe), CHECK status IN
(pending, sent), индексы по d и status. Скрипт создания:
~/digest_log_create_v2.sql (sha256 9a3b20d2cf20b5d4aa3ed7f02aeb639eb51f95adda42fdc27921e0c0671323d9,
47 строк / 3095 байт). Только добавление строк (I2), UPDATE только
pending→sent и перезапись pending при повторной вставке.

Workflow «MAIA Digest», id AFNTI7dZuu2RNF6b, versionId
60a2671d-8980-4559-9099-077dc7021e0b, 22 узла, 15 connections.
Создан 10.11 скриптом ~/digest_workflow_create_v2.py (sha256
9396c0bb27af402474eb9cd456f09f066549d7f3c554b3d121afff063dcc2e3d,
407 строк / 22815 байт), POST через Python (L7), без активации.
Credentials: Postgres Vf0XETwZzK1j2um6, Telegram VfyxOKPqufFLW88j.
⚠️ 04.12: живой versionId = activeVersionId = db91cbc9-4d32-4cdc-9c6e-70feaf092ed6 (updatedAt 2026-11-10T11:35:21Z); 60a2671d-... выше — версия создания 10.11, история.

Схема: триггер каждые 30 минут; выпуск раз в сутки при первом
запуске после 09:00 Europe/Kyiv, если за сегодня нет sent-строк;
пул — arxiv_cs_ai и arxiv_cs_lg (оценки новой модели с 26.10, без
meta.groq.rescored, статусы relevant/irrelevant/processed, Announce
Type не replace и не replace-cross, received_at не старше 7 суток,
статьи нет в digest_log как sent); топ-15 по score без порога
(фактический порог 16.11 = min score в топ-15 = 7; ниже 7 —
403 из 592, 68%); при
равных score cs.AI и cs.LG чередуются, внутри источника свежие
вперёд; по понедельникам — проба из 3–5 случайных отсечённых
статей (kind probe). Без LLM. Сообщение: parse_mode HTML,
экранирование &, <, >, до 4096 символов. Названия статей — на
английском (решение Архитектора 10.11, известное ограничение, не
задача).

Защита от повторов и блэкаутов: статьи при сбое отправки остаются
pending и возвращаются в пул; update sent отмечает только id этого
выпуска; узел «IF insert ok» перед Telegram; ошибка запроса пула
пишется в failures (provider digest_pool), пустой пул не пишется.
Обрыв питания между отправкой и отметкой sent даёт один повтор
сводки («хотя бы один раз»). Окно пула 7 суток: при простое дольше
недели статьи выпадают. Граница суток: худший случай — пропуск дня,
не дубль.

Ручной запуск 28209 (10.11, 13:23 EET): success, все узлы по
true-веткам, Telegram ok=true, длина текста 2251, в digest_log 15
строк sent (d 2026-11-10, kind top), pending 0; все 15 статей в
incoming_messages со score и Announce Type не replace/replace-cross;
новых failures нет; Digest остался active=False; Analyzer и MAIA
Pulse не тронуты.

L3-бэкап: ~/maia_project/backups/2026-11-10_pre_digest/ (дамп
maia_memory 13552248 байт, права 600; экспорт 9 workflow;
SHA256SUMS; секретов 0; каталог 700).

Данные для графика: на 10.11 пул — 29 статей; до этого сводка за
день на новой модели собиралась из 145–201 оценённых статей.
failures max id = 29 на 10.11 по отчёту АДМ MS 204; содержимое
id 27–29 в отчёты не вошло — НЕИЗВЕСТНО.

Расписание: active=True подтверждено командой (MS 455, 15.11;
vid=db91cbc9). Первый выпуск по расписанию — 11.11 после 09:00.
За 17–26.11 — 10 выпусков top (по 15) и 1 probe (5, 23.11); все
sent (MS 535).

### Credential n8n — только id
«MAIA Notifier Bot» — id VfyxOKPqufFLW88j, тип telegramApi.
«Postgres account» — id Vf0XETwZzK1j2um6, тип postgres. Регистр
букв важен. Значения секретов не вносятся (I7).

### Живая схема MAIA Map (служба)
Интерактивная 3D-схема работы системы. Каталог ~/maia-map
(server.py 533 строки, sha256 175d2347d16a1b0b57f2f29d0f5b4652379388b9f9f35eceb1706d906021b34c;
index.html; app.js; vendor/3d-force-graph.min.js — библиотека
3d-force-graph 1.80.2, лицензия MIT, локальный файл без обращения к
интернету). Адрес http://127.0.0.1:3002, слушает только 127.0.0.1,
только GET, проверка заголовка Host, заголовок
Content-Security-Policy, пароля нет (решение Архитектора по I14).

Данные собирает сама и отдаёт браузеру только метаданные:
контейнеры (docker, нагрузка из Glances), узлы и связи workflow
(n8n API, только GET; ключ читается из ~/maia_project/.env, в
браузер не уходит), последние запуски, состояние ядра (/health).
Опрос раз в 10 секунд. На схеме 82 узла и 176 связей на 13.11:
6 контейнеров, 70 узлов workflow, 6 внешних сервисов; неактивные
workflow скрыты.

Анимация трёх видов (подписана на странице): нагрузка контейнеров
(реальная), проверка состояния каждые 10 с (не трафик), запуски
n8n (по данным запусков). Режимы «Демо» и «Повтор 60 минут».

Автозапуск: systemd-юнит /etc/systemd/system/maia-map.service
(sha256 409cf8ad667e56b4bba0283cda27b3553db672714db7e4cb18f3d50dd434e3c4),
User=shaen, Restart=on-failure, RestartSec=5, вывод в
~/maia-map/map.log. Команды: sudo systemctl start|stop|restart
maia-map.service; откат: disable --now, удалить юнит,
daemon-reload. Проверки АДМ 13.11: защита отдачи файлов (выход из
каталога vendor невозможен, 14 запросов), восстановление после
kill -9 за 5 с. Проверка после перезагрузки — за Архитектором.

Прототип страницы через n8n (workflow «MAIA Map», id
R1AoF8dqm1TNFpMd) Архитектор отверг как неподходящий: он
неактивный, остаётся как есть (не включать, не менять, не
удалять). Файл ~/maia_map_preview.html — устаревший макет.

Схема показала: workflow HackerNews активен, последний запуск
(12.11 14:00) завершился ошибкой. См. уточнение в разделе N8N —
СТАТУС ИСТОЧНИКОВ (выше) и в ИЗВЕСТНЫХ ПРОБЛЕМАХ (ниже).

Решение Архитектора: схема строится отдельной службой, а не
React-приложением по адресу /topology/data в nc_core.py (L14, I14).

## MAIA Error Logger и errorWorkflow (15.11.2026)
Workflow «MAIA Error Logger» (id v6Pmqi78sAzDOHwf, versionId
744e03f1-b7ed-4937-b0b5-f30191949c3f, 3 узла: Error Trigger →
Format failure → PG Insert Failures). ДОЛЖЕН быть активен
(active=True): неактивный n8n не запускает (доказано тестом).
Своего расписания нет. Пишет в failures: provider по имени workflow
(arxiv_cs_ai, arxiv_cs_lg, github_trending, hackernews, coingecko,
test_collector, прочее — workflow_<имя>); error — первая строка до
300 символов; context — workflow (id, name), id запуска, mode,
lastNodeExecuted, error_type; action_hash = md5(provider | узел |
первые 100 символов error | час UTC), то есть одна запись в час на
одинаковую ошибку. Скрипт ~/error_logger_create.py
(sha256 42ed5f9252954a004b290c398558f10802740435e277256aba1313aa6bb8908a,
167 строк / 7746 байт).

В настройки трёх сборщиков добавлен settings.errorWorkflow =
v6Pmqi78sAzDOHwf (PUT через Python 15.11 ~00:08 по местному):
«MAIA — ArXiv cs.AI» (98Y9HRlPQMsWx2bG, versionId
5a9a095a-baf5-448c-bae5-219c6143abdf), «MAIA — ArXiv cs.LG»
(n506mC37M7R81dqk, 1780c6f8-a8b6-434a-890a-d353fa99487e), «MAIA —
GitHub Trending AI/Agents» (TRuIG3OhBJ9ykdY0,
034703bc-5a5f-4c33-abea-cdbbc62f8ef9); у всех versionId равен
activeVersionId, узлы, связи и расписание не менялись (хеши
совпали). Скрипт ~/errorwf_set.py
(sha256 43b82f9d013b687f224a4a7ea3203c872ea1b2d25370fafef2ed4b0808812d5c,
114 / 5058). L3-экспорт: ~/maia_project/backups/2026-11-14_pre_i6/
и .../2026-11-14_pre_errorwf/ (права 600, секретов 0).

Особенности API n8n 2.18.7: PUT отклоняет поле active (400;
включение и выключение — POST /activate и /deactivate); PUT
отклоняет ключ binaryMode в settings (400; n8n ставит его сам),
поэтому в PUT передаются только executionOrder, callerPolicy,
errorWorkflow (на GitHub первый PUT дал 400, повтор с фильтром —
200).

Временный «MAIA TEST error source» (hq1X4LrJJnOCjOIG, versionId
8747e576-223f-43c3-beb2-bc357da5dc58, active=False; скрипт
~/test_error_source_create.py,
sha256 a59bc414df0c84d0261a77e6fd112af7338cc5b111a162fe11cbf336d2d914f1):
тест 14.11 дал запись failures id 34, provider test_collector
(остаётся навсегда, I2); 5 падений за час дали одну запись.
failures max id = 34 на 15.11 (число строк таблицы не измерялось).

Ограничения: журнал ловит только ошибку запуска; пустой ответ
источника без ошибки (например пустая лента arXiv 12.11) не
ловится. errorWorkflow не прописан в Pulse, Digest, Analyzer,
Enrich (у Analyzer свой журнал ошибок внутри). Запуск сборщиков
по расписанию после PUT подтверждён 15.11 (запуск 21:00 UTC,
все success). За 17–26.11 ошибок сборщиков не было (Error Logger
— 0 запусков за 9 суток). НЕ ПРОВЕРЕНО: срабатывание журнала на
реальной ошибке сборщика.

### POST — потребитель базы MAIA (read-only)
POST (пилот, ~/post, публикации пока только Telegram, по слову
Архитектора) читает базу скриптом get-digest.sh через docker exec
maia-db psql: digest_log JOIN incoming_messages; поля digest_log.d,
article_id, kind, payload (score, title, url); incoming_messages.id,
source, raw_text, meta->'groq' (reason, tags); в базу POST ничего
не пишет; при изменении этих таблиц и ключей POST сломается молча;
контракт POST: docs/maia-input-contract.md в репозитории POST.

### Карточки статей: первая проба (02.12)
Три карточки (arXiv 2611.31511, 2611.31271, 2611.33160) заполнил
внешний чат с веб-поиском (назвался «GPT-6», по его словам; ссылки
в ответах несут метки сервиса ChatGPT, метки не использовать) по
промптам КОНЦЕПТ. Проверка КОНЦЕПТ по тексту страниц:

2611.31271: сверено всё, кроме приложения D (текст в выгрузке
оборвался); авторы, лицензия CC BY 4.0 (в шапке), дата подачи
8 ноября 2026 (штамп arXiv), числа, цитаты, ограничения совпали.

2611.33160: утверждения, цитаты, автор и журнальные данные
(AI Plus, DOI 10.59717/ipj.aiplus.2026.100010) совпали; кода
автора нет (position paper), карточка это отметила верно; ошибки:
номера источников [13] вместо [12] (DeepSeek-V4-Pro) и [79] вместо
[80] (BrowseComp) (опровергнуто, см. Исправление 03.12); «дата версии 30 августа» неверна (это дата
правок автора после журнальной публикации, не дата подачи) (опровергнуто, см. Исправление 03.12);
лицензия в полученном тексте шапки не видна (не подтверждена) (опровергнуто, см. Исправление 03.12); две
цитаты с формулами не дословны; одна ссылка подписана неверно
(ведёт на arXiv вместо Chroma).

2611.31511: авторы и организации, числа таблицы 1 и доли 96,6% и
92,9% совпали со страницей проекта; репозиторий авторов содержит
один README «Code and Paper Coming Soon», кода нет; карточка это
отметила, но дала метку «КОД РАБОТЫ» (вводит в заблуждение);
страница проекта получила метку «УПОМЯНУТО» (ошибка постановки
КОНЦЕПТ: не было метки «СТРАНИЦА АВТОРОВ»); в паспорте не было
площадки (CoRL 2026 Learn@Deploy workshop) и лицензии (CC BY 4.0,
по странице проекта); числа NBT, названия разделов и цитаты из
текста статьи КОНЦЕПТ не сверял (страница arXiv не открылась
из-за лимита запросов у КОНЦЕПТ).

Общее: все три карточки сами отметили непроверенное (сверка с
OpenAlex не проведена, кода нет); метки отслеживания (utm_source)
в ссылках остались вопреки правилу; номера источников и адреса
ссылок модель путает.

Исправление 03.12. Эти три замечания КОНЦЕПТ ошибочны: автоматическая
проверка АДМ (03.12) подтвердила [13] DeepSeek-V4, [79] Wei et al.
(запись BrowseComp), штамп "30 Aug 2026" и лицензию CC BY 4.0 в шапке.
Лицензия 2611.31511 в шапке arXiv: "arXiv.org perpetual non-exclusive
license" (CC BY 4.0 КОНЦЕПТ ошибочно взял со страницы проекта).
Причина, по которой номер ID 2611 при штампе 30 Aug, не установлена.

### Автоматическая проверка карточек (03.12)
Скрипт ~/card_check/check_card.py (запуск:
python3 check_card.py ARXIV_ID [--raw-snippet СТРОКА]; данные
quotes.json; резервные check_card_v1.py и quotes_v1.json; sha256:
check_card.py 4e199ebfb2a1be796ba2c42a7968c6b5ee2d12a7fe0d7a8ab74fb49296ba3622,
quotes.json 49810217f2398aa7d073773471f246971f7ae98e8713bbfc5de719825dcb5f03).
Получает https://arxiv.org/html/{id} (User-Agent
"maia-research-probe (read-only, low volume)", пауза не меньше
4 секунд, при 429 и 5xx 60 секунд и один повтор, до 3 запросов на
запуск), превращает HTML в текст, пропускает теги annotation (в HTML
arXiv каждая формула записана дважды: в разметке и в TeX-аннотации,
252 тега <math у 2611.31511), проверяет цитаты (FOUND, FOUND-NOSPACE,
PARTIAL, NOT FOUND), числа, лицензию и штамп даты из шапки, DOI,
ссылки на github.com, huggingface.co, gitlab.com, github.io и записи
списка литературы по ключевым словам.
Итог на трёх карточках (отчёт АДМ MS 8, 03.12): цитат найдено
10 из 10 (2611.31271: FOUND 10, PARTIAL 0, NOT FOUND 0, CC BY 4.0,
08 Nov 2026), 7 из 7 (2611.33160: FOUND 7, NOT FOUND 0, CC BY 4.0,
30 Aug 2026, DOI найдена), 12 из 12 (2611.31511: FOUND 11,
FOUND-NOSPACE 1 — одна без учёта пробелов, NOT FOUND 0, arXiv.org
perpetual non-exclusive license, 23 Nov 2026); чисел с нулём вхождений
нет; лицензия и штамп даты совпали. Доказывает: цитата есть в тексте,
число найдено, лицензия и штамп совпали. Не доказывает: верность
пересказа, авторов и организации, работу ссылок.

### Извлечение ссылок из текста статьи (03.12)
Скрипт ~/card_check/extract_links.py (стандартная библиотека Python;
запуск: python3 extract_links.py ARXIV_ID [--check]; sha256:
6d9fd96e7e0309ab297a82a4b1012383dcba88921e1ac822bfdfda2b7f81fa02;
импортирует классы из check_card.py, сам check_card.py не менялся —
sha256 4e199ebfb2a1be796ba2c42a7968c6b5ee2d12a7fe0d7a8ab74fb49296ba3622).
Получает https://arxiv.org/html/{id} (User-Agent "maia-research-probe
(read-only, low volume)", пауза не меньше 4 секунд к arxiv.org и не
меньше 2 секунд к остальным сайтам, без ключей), делит ссылки по
положению (HEADER, BODY, REFS), исключает служебные ссылки arXiv и
LaTeXML, creativecommons.org, переносит DOI и arXiv-ссылки в счётчики,
адреса почты выводит только как домен; даёт подсказку метки
(СТРАНИЦА АВТОРОВ?, КОД?, ДАННЫЕ?, НЕЯСНО в тексте; УПОМЯНУТО в списке
литературы); с ключом --check проверяет ссылки запросом GET и
репозитории GitHub через API (число записей в корне, есть ли файлы
кода); пишет ~/card_check/links_{id}.json (права 600).
Результаты на десяти статьях (отчёт АДМ 03.12, 17 GET к arxiv.org
из 20 и 10 внешних GET/API из 40): страница авторов найдена (GET 200)
у 2611.31511 (adrrp.github.io/vla-ood-robustness, BODY/HEADER 4/5,
REFS 0), 2611.31954 (lin0e0.github.io/TauPrune-VLA/, 1/1, REFS 0) и
2611.33162 (multinet.ai, GET 200); репозиторий авторов с файлами кода
проверен API (200) у 2611.33162 (github.com/ManifoldRG/MultiNet-v2.0,
6/7, REFS 0, в корне 41 запись, GET страницы Errno 104 Connection reset
by peer) и 2611.31442 (github.com/pelloran-inc/pelloran-safety-lens,
2/2, GET 200, в корне 20 записей); не проверен API 2611.31794
(github.com/microsoft/agent-lightning в BODY, 4/5, REFS 6, подсказка
НЕЯСНО); в BODY и HEADER нет ссылок на код или страницу авторов у
2611.31271 (0/0, REFS 26), 2611.33160 (0/0, REFS 20), 2611.31873
(2/2 только mailto, REFS 24), 2611.31938 (0/0, REFS 2), 2611.28483
(0/0, REFS 18).
Ограничения (подсказки — только подсказки; метку ставит модель,
проверяет автоматика и человек): подсказка путает код и страницу при
близких словах (33162 получил СТРАНИЦА АВТОРОВ? при окне "Code:" и
"Project page:"); служебные ссылки раздела "NeurIPS Paper Checklist"
попадают в BODY (33162); одна запись списка литературы может дать две
строки из-за кодирования пробела ([71] в 33160: %20 и \%20); для
репозиториев из REFS API не запрашивался.
Файлы в ~/card_check/: check_card.py, check_card_v1.py,
check_card_v2_backup.py, extract_links.py, quotes.json, quotes_v1.json,
links_*.json (10 файлов, права 600).

### Проверка карточек партий 1 и 2 и сверка с OpenAlex (05-06.12)
Способ (АДМ): одноразовый Python через stdin, по одному GET на статью к arxiv.org/html, проверки через функции check_card.py (сам не менялся, sha256 4e199ebfb2a1be796ba2c42a7968c6b5ee2d12a7fe0d7a8ab74fb49296ba3622). quotes.json: sha256 49810217f239...5f03 (до 05.12, копия quotes_v2_backup.json) → 348168e8401becf2a6335e7109cb22f47b0df6615620af90a80d8405415f02ef (после партии 1, копия quotes_v3_backup.json) → dafebcb18f34a77b3ea4eecde797c6a231ff1b3a54200d7275126f8b4e540a5e (после партии 2).
Партия 1 (05.12; 31954, 33162, 31442, 31794): цитат 27, FOUND 25, NOT FOUND 2 (33162 №5: в тексте предложение продолжается после запятой, "this" со строчной, регистр; №10: в статье стоит текст ссылки "paperswithcode.com/datasets"); числа найдены все; версия, категория, штамп и лицензия совпали. Шапка: у 31954 индексов привязки нет (организации общим блоком, привязка 1,2 только на странице проекта); у 33162 и 31442 явная; у 31794 один блок под Microsoft Research Asia. В 33162 в тексте статьи "\workshoptitle VLM4RWD", "NeurIPS 2026" не найдено (есть на странице проекта multinet.ai). Страница lin0e0.github.io/TauPrune-VLA/: GET 200, слово «Code» есть, у кнопки нет внешнего адреса. GitHub API: ManifoldRG/MultiNet-v2.0 лицензия MIT, 41 запись в корне, evaluation_harness.py, run_eval.py, play_task.py и gridworld, interface, scorer, mazes есть; pelloran-inc/pelloran-safety-lens AGPL-3.0, 20 записей, scripts, tests, data, lenses, results, README.md, REPRODUCE.md, pyproject.toml есть, первая строка README "# pelloran-safety-lens"; microsoft/agent-lightning MIT, 18 записей, каталог skills.
Партия 2 (06.12; 31873, 31938, 28483): цитат 29, FOUND 29; числа найдены все, кроме "18.3%" (0 вхождений; число 18.3 найдено, в тексте "18.3 percentage points"). Шапка: 31873 v1 cs.AI 24 Nov 2026, лицензия arXiv.org perpetual non-exclusive license; 31938 v1 cs.AI 24 Nov 2026, CC BY 4.0; 28483 v1 cs.LG 21 Nov 2026, arXiv.org perpetual non-exclusive license. Разделов Limitations, Future work, Discussion нет у 31873 (есть 7 Conclusion) и 31938 (6 Conclusion); у 28483 есть 7 Limitations (подпункты Templates, Exactness, Scope, Side effects, The rule and its audit, Validation is not test, Rounds, Hardware, Cost найдены), 8 Future work, 9 Conclusion. Название раздела 3.2 в 31873: "3.2. Repository Sourcing and Quality-Aware Candidate Mining".
Урок: внешние чаты брали версию и лицензию из метаданных arXiv (API, OAI) и писали «штамп не виден»; на странице arxiv.org/html штамп и лицензия в шапке видны (проверка АДМ). Данные шапки в карточки берутся только из проверки АДМ.
OpenAlex (06.12, АДМ): 3 запроса к api.openalex.org (2 пакета по 5 DOI и 1 по адресу страницы), x-ratelimit-remaining 996, 995, 994 из 1000; 3 запроса к arxiv.org/html. Найдены все 10 статей; 31873 и 31938 совпали полностью; у 31954, 31794, 31511, 31271 авторы совпали, организации различаются (см. CARDS_stage1.md); у 31442 и 28483 в OpenAlex организации нет; у 33162 пятый автор Hongda Ren (в шапке Hangliang Ren); 33160 по arXiv DOI не найдена (журнальный DOI 10.59717/ipj.aiplus.2026.100010), найдена по адресу страницы. Гипотеза КОНЦЕПТ (не проверено): часть «ненайденных» в enrichment объясняется тем же.

### Проба Cloudflare Workers (08-09.12, АДМ; пробный сайт без данных MAIA)
Аккаунт Cloudflare, бесплатный тариф, отдельная почта проекта; при регистрации (со слов Архитектора) карта, телефон и паспортные данные не запрашивались; свой домен не подключался. Пробный воркер maia-probe, адрес maia-probe.novacortex-maia.workers.dev (имя поддомена novacortex оказалось занято, выбрано novacortex-maia). Файлы в ~/site_probe/: wrangler.jsonc, src/worker.js, public/ (index.html, probe.json, feed.xml); wrangler 4.86.0, node v20.20.2, npx 10.8.2. Скрипт worker.js при run_worker_first: true передаёт запрос в статику и пишет console.log в формате JSON с полями t, method, path, ua, status. sha256 (проба 1): wrangler.jsonc 3eb7a6773828040e5ca2d51cba50af952f1aa1cdca427e680be39cc4a0d869f2, src/worker.js bd9bcf48ff1f990ff45869ba3fbe26fbf06a3a0a1ada9f7b3bf983b63699357f, public/index.html e69866e3b13508da2e047ed82488944dbb95f17fe42424a618e5ad69caa1d113, public/probe.json 1f3fca02ea431fa1c814f716ef95c073c29acdc9acbb5e8546e832470750f1f8, public/feed.xml e87854e5ab2cb4daa5507718464d1328cedc8405c9f1489a3761fd166bf0fc72. Проба 2: wrangler.jsonc с "logs": {"enabled": true, "invocation_logs": false}, sha256 9258fb95faa632068bfc36b465a8e291593e3a5b567fd80b398572c2c88c945a (копия прежнего wrangler.jsonc.v1). Version ID: 5bac8247-8467-458d-a6b2-677d025091a9 (проба 1), f2428b90-5724-4e5d-9fa0-3b2b064b90ad (проба 2).
Проба 1 (09.12, 10:49 EET): /probe.json, /feed.xml, / вернули 200 с Content-Type application/json, application/xml, text/html; /no-such-file вернул 404. Запрос настоящим Python urllib (подпись Python-urllib/3.12) получил 403, тело «error code: 1010». Подписи python-requests/2.32, Chrome/130, ProbeAgent/1.0 (+test) и пустая подпись получили 200. В живом потоке (wrangler tail) события содержали заголовки запроса, среди них cf-connecting-ip, x-real-ip и cf-ipcountry (значения не выводились).
Проба 2 (09.12, окно 09:18-09:22 UTC): десять запросов GET к /probe.json. Настоящий urllib и curl с той же строкой Python-urllib/3.12 получили 403 (ошибка 1010), то есть блокировка идёт по строке подписи. Восемь подписей (python-requests/2.32, Python/3.12 aiohttp/3.9.5, Go-http-client/2.0, Wget/1.21.4, curl/8.5.0 по умолчанию, node, Java/17.0.9, ProbeAgent/1.0 (+test)) получили 200. В живом потоке получено 8 событий; два заблокированных запроса в потоке отсутствуют, то есть до скрипта не доходят. В живом потоке заголовки запроса с cf-connecting-ip и x-real-ip присутствуют (значения не выводились). Тот же набор из десяти подписей, запрошенный у главной страницы shaenxxx-commits.github.io (только GET), получил 200 у всех десяти, включая настоящий urllib.
Панель Cloudflare (со слов Архитектора, 09.12): общий журнал «Logs > HTTP requests» за окно показал 10 событий, из них 2 заблокированных («Mitigated by Cloudflare») и 8 успешных; поля события: cacheStatus, clientCountryName, clientIP, clientRequestHTTPHost, clientRequestHTTPMethodName, clientRequestPath, datetime, edgeResponseStatus, originResponseStatus, rayName, securityAction (подписи клиента среди полей нет; поле с адресом клиента есть). Журнал воркера («Observability > Logs > Workers»): 8 событий за окно (Success 8, Errors 0); поля: служебные $metadata.* и $workers.* (включая вложенный запрос с method, url, path) и наши t, method, path, ua, status; поля с адресом клиента нет. Предустановленные интервалы времени в панели: от Last 30 minutes до Last 30 days; отдельного указания срока хранения нет. Прямой кнопки выгрузки в просмотре журнала нет (меню «...» не раскрывалось); в левом меню Observability есть раздел Export (настройка потоковой выгрузки), что он выгружает и бесплатен ли, не проверено.
Документация Cloudflare (читал КОНЦЕПТ 07.12, не проверено в панели и пробой): статические файлы Workers раздаются бесплатно без лимита; при run_worker_first на выбранных путях действует лимит 100 000 вызовов Worker в сутки на бесплатном тарифе, при превышении запросы к этим путям получают ошибку 429; хранилище KV на бесплатном тарифе допускает 1 000 записей в сутки; Workers Logs на бесплатном тарифе: 0,5 ГБ в сутки и хранение 7 дней по странице тарифов, действующей с 01.12.2026 (прежняя страница называла 3 дня); в описании программного интерфейса есть раздел наблюдаемости Workers (не пробовался). По независимому прогону внешней модели (не проверено): на Cloudflare Pages проверка браузера (Browser Integrity Check) не отключается; на собственном домене её можно настраивать.
Выводы по пробе: журнал воркера при отключённом журнале вызовов не содержит адреса клиента; заблокированные запросы видны только в общем журнале Cloudflare (без подписи клиента, но с адресом, который Cloudflare хранит независимо от нас); клиенты со строкой Python-urllib на workers.dev до скрипта не доходят; GitHub Pages не блокирует ни одну из десяти подписей, но журнала запросов владельцу не даёт (по документации и обзорам, не пробовалось).
Не проверено: срок хранения журнала в панели; выгрузка журнала воркера через программный интерфейс; что выгружает раздел Export и его цена; доля ИИ-агентов с блокируемой подписью; поведение при превышении лимита вызовов; условия использования Cloudflare для нашего контента; доступность JSON и RSS при реальных данных.
Состояние: пробный воркер и каталог ~/site_probe/ (включая .wrangler/) оставлены; ~/site_probe/tail_probe.jsonl удалён (содержал значения адресов); токены в документы не вносились.

### Сайт «Сверка» (опубликован 12.12.2026, АДМ)
Адрес: https://sverka.novacortex-maia.workers.dev (воркер sverka, версия c55cea44-c8ef-47c0-af34-0eda205455e9; wrangler 4.86.0, на момент выкладки wrangler сообщал о доступном обновлении 4.173.1; node v20.20.2, npx 10.8.2). Репозиторий поправок: github.com/novacortex-maia/sverka (публичный, Issues включены по отчёту АДМ MS 18, README 26 строк, ветка main; README исправлен Архитектором, коммит 457da7d, со слов Архитектора).
Сборка: ~/site_build/build.py (sha256 fafbe186d260fc5b1a91768bdfa66e4a447e05f2d861abe0161bfdebbd4784e4, 22588 байт; копии build.py.v1 223e0a9ed854bc54823160b907387d4a6a1385cb4533975597d56e5b841f12a6, build.py.v2 5035ede6c4e707de0a74fc529018b3763a640ae5d1d93e13dae2494ff194a05b, build.py.v3 6a22e1a205e41e7ef8318f5cdff054bdc49c035fc8594b0e7b9c82a411a1e80d); настройки: BASE_URL sverka.novacortex-maia.workers.dev, ISSUES_URL github.com/novacortex-maia/sverka/issues, NOINDEX True. Скрипт читает ~/maia_project/docs/CARDS_stage1.md и GUILD_CHARTER.md, собирает карточки 2611.33162, 2611.31442, 2611.28483, 2611.31511, 2611.31271 (в таком порядке), не публикует поле «Применимость к MAIA», делает в «Источнике текста» две замены (внешний чат на ИИ-модель, проверка АДМ на автоматическая проверка), не ставит ссылку на paperswithcode.com/datasets, пишет public/ (index, about, rules, 5 карточек в html и json, feed.xml, style.css). Выкладка: ~/site_deploy/ (wrangler.jsonc sha256 32f47443619a4350253d7b15e2583748c1d70e34d225d1fdc7a6763d6e733a22: name sverka, run_worker_first true, observability enabled, invocation_logs false; src/worker.js sha256 bd9bcf48ff1f990ff45869ba3fbe26fbf06a3a0a1ada9f7b3bf983b63699357f, тот же, что в пробе).
sha256 опубликованных файлов (совпали с локальными, проверено АДМ по GET, MS 28): about.html 07d148eeab635a0f87dd3c484162197a8633c756bc0ca74ff870bda9d246679d; index.html 99e1981d36378a300f1e80947cfddb82aa16658fa02123486e56ab4b1f2a1d5b; rules.html 5dc54c96b8dd6645834213ca3797fcd818b79d7e8768df6622365a1d4f58bd9b; feed.xml 125c406d114a75e227a3d2b365dd1a0b3f15c74f2f4174059a53f49e0aae9f07; style.css 57bc80324f42dba61e567bf15b6e2e1869d8ba3e44eded7e120f915caf29a3e1; cards/2611.28483.html dd08a1115a9f57ae08e568f044ef5fa9f3082b5968adaea180f285835b256184, .json c22bda07bbbc286fda8b87661f552b072ec775c62015cfad78a496ac9e70162f; cards/2611.31271.html f964d0125f2c0ecc161e28f7cf1ddaa56b7b067d0ccd9cf321e06b8de1f9c9c7, .json d5a30f8dda6ba408064c18e29b915240b5701d61ff4203f3bb8828d32ad5f500; cards/2611.31442.html e9b5d515bc6724553ef8bf7569d267167869798b2916453902fc85c30741fa1e, .json 59322a651c4dbdfb1ea051f50f1ba912cadbdcd15dd064536d1d783ae88b0768; cards/2611.31511.html ac30a62278afd3add4bbe509354299b67b0fc3a5cccb59872110248bd781d1b8, .json e8cc420be77801c3ad06654de253b81131f2ffeff2b9c4223cb4ee69126289e8; cards/2611.33162.html 3a26c2a93a28a83c9f4e275299352635d76139ee3ac18c8af1971c12acd91d99, .json 41f7d433cd08cba994d4e3e94901949208d377a74f745f12ef1d8ae560d9dd33.
Проверки перед выкладкой (АДМ, 12.12): 14 файлов public/ без изменений в хешах с предыдущих сборок; почт, меток слежения, служебных слов (Применимость, АДМ, АРХИВАТОР, КОНЦЕПТ, «внешним чатом», maia-probe, maya) в публичных файлах нет; 10 уникальных внешних ссылок из JSON вернули 200 (GET, MS 15); JSON, XML, HTML валидны.
Проверки после выкладки (АДМ, MS 28, 12.12 около 21:40-21:52 EET): wrangler загрузил 15 статических файлов (сообщалось «Read 16 files»); / вернул 200; пути *.html и /index.html отвечают 307 на путь без расширения (/about, /rules, /cards/<номер>) и затем 200; .json отдаются как application/json, feed.xml как application/xml, style.css как text/css; /no-such-file даёт 404; запросы curl по умолчанию и с подписью ProbeAgent/1.0 (+test) к /cards/2611.33162.json дали 200 и тот же хеш. Живой поток (wrangler tail): 4 события из 4 запросов; в живом потоке в заголовках запроса присутствуют cf-connecting-ip и x-real-ip (значения не выводились). Сохранённый журнал воркера в панели (со слов Архитектора): за окно 19:50-19:52 UTC видны 4 события; поля: t, method, path, ua, status, служебные $metadata.* и $workers.* (вложенный запрос с method, url, path); поля с адресом клиента нет; 404 отображается как событие со status 404 и path. Просмотр в браузере (со слов Архитектора): главная, карточка 2611.33162, «Что значит „проверено“», «Правила» открываются, оформление подтягивается, ссылки между страницами работают, тексты читаются. Не проверено: срок хранения журнала в панели; выгрузка журнала воркера по программному интерфейсу; причина «16 файлов прочитано, 15 загружено» (в ~/site_deploy/public/ 15 файлов, все хеши совпали); внешний общий журнал Cloudflare «HTTP requests» хранит адрес клиента независимо от нашей записи (поле clientIP, см. подсекцию пробы), мы его не выгружаем.
Пробный воркер maia-probe (maia-probe.novacortex-maia.workers.dev) и каталог ~/site_probe/ не менялись и не удалены.

### Срез 05.12-12.12 (12.12.2026, АДМ, только чтение, отчёт MS 8)
Хост: date 12.12 02:40 EET, uptime 50 минут. Диски: / 98G, занято 59G, свободно 35G (63%); /mnt/shared 448G, занято 376G, свободно 72G (84%); неделей раньше занято 269G, причина роста не выяснялась. maia-map.service active (running) с 01:52:46 EET; maia-watchdog.timer active (waiting). docker ps -a: 12 контейнеров, 7 активных (nc_glances, maia-core-v2, maia-db, n8n, maia-lab-sentinel, maia-forwarder, portainer), 5 остановлены (Exited, 2 months ago).
Workflow (n8n API GET): 13 всего, 8 active=True, 5 active=False; новых нет; versionId = activeVersionId у восьми активных и совпадают с эталоном среза 04.12 (в том числе Analyzer a6da61ec-3f78-4fac-9040-fb295c2f99e9).
Запуски 04.12-12.12 по суткам UTC (success/error/crashed): Analyzer 53, 28, 30, 26 (+1 crashed 07.12), 16, 16, 8, 17, 3; error 0 везде; сборщики cs.AI, cs.LG, GitHub одинаково: 7, 4, 4, 1, 2, 3, 1, 1, 12.12 запусков нет; Digest и Pulse: 27, 14, 15, 13, 8, 8, 3, 9, 2; OpenAlex Enrich: 53, 28, 30, 26, 16, 16, 8, 17, 3. Error Logger: 0 запусков за весь доступный период (API отдаёт 1171 запуск от 2026-11-27T19:00:03Z).
failures: 44 строки, max id 65, строк с id больше 65 нет. pulse_log: последняя строка id 36, d 2026-12-11, sent. digest_log: выпуск top по 15 sent каждый день 04.12-11.12; 07.12 дополнительно probe, 5 sent.
Состав топа дайджеста (cs.AI / cs.LG) по дням: 28.11 8/7; 29.11 12/3; 30.11 12/3 (probe 4/1); 01.12 14/1; 02.12 9/6; 03.12 14/1; 04.12 12/3; 05.12 10/5; 06.12 14/1; 07.12 15/0 (probe 2/3); 08.12 14/1; 09.12 14/1; 10.12 14/1; 11.12 10/5. Причина малой доли cs.LG не установлена.
incoming_messages на 12.12: arxiv_cs_ai pending_review 15909 (всего 21532, max received_at 11.12 13:00 UTC); arxiv_cs_lg 18636 (всего 22958, 11.12 13:00 UTC); github_trending 2364 (всего 3761, 11.12 13:00 UTC); cointelegraph 271 (всего 280, 11.12 17:55 UTC); одна строка pending_review с source вида числового chat_id (received_at 25.11, значение не выводилось).
docs/: HEAD = origin/main = e6cdfac, status пуст (до этой точки). ~/citation_test/: sample_2026-11-26.csv и result_2026-11-26.csv, sha256 совпали с эталоном.

### Проверка английских карточек CARDS_en.md (15-16.12, АДМ, отчёты MS 31 и MS 33)
Основание: CARDS_en.md в HEAD 763986e, по одному GET на статью к arxiv.org/html через функции check_card.py (сам не менялся), 10 запросов к arxiv.org во второй проверке (страницы abs и html). Версия на 15.12: 2611.33162 v2 (28 Nov 2026), 2611.31442 v1 (23 Nov), 2611.28483 v2 (09 Dec 2026; в карточке v1), 2611.31511 v1 (23 Nov), 2611.31271 v1 (08 Nov); licence в шапках совпала, кроме 28483 (версия). Цитаты (Claims и Limitations, от трёх слов): 2611.33162 7 из 7, 2611.31442 4 из 4, 2611.31271 5 из 5, 2611.31511 6 FOUND и 1 PARTIAL (формула «\approx 0» в карточке, «≈0» на странице), 2611.28483 по странице v2 0 из 6 (по странице v1 6 из 6; числа 19.95, 41.05, 10.25, 32.86, 1,023,000, 15,845 найдены 4, 7, 3, 4, 7, 3 раза; фраза «Of the 45 single modules» найдена). Числа с нулём вхождений: 28483 (19.95, 41.05, 10.25 на странице v2), 31511 («+0.026» без знака найдено).
История версий (страницы abs, 16.12): 2611.33162 v1 02 Sep 2026, v2 28 Nov 2026 (Comments: «13 pages, 6 figures, 4 tables. Preprint»); 2611.31442 v1 23 Nov 2026 (Comments: 27 pages, 6 figures, 8 tables, код, линзы, ловушки и данные с DOI архива Zenodo); 2611.28483 v1 21 Nov 2026, v2 09 Dec 2026 (Comments: «34 pages, 10 figures, 14 tables. v2: substantially extended, new co-authors»); 2611.31511 v1 23 Nov 2026 (Comments: «Presented at the CoRL 2026 Workshop on Robot Learning at Deployment (Learn@Deploy)»); 2611.31271 v1 08 Nov 2026 (Comments: «Accepted at NeurIPS 2026 (Position Paper Track). 27 pages, 3 figures»).
Статья 2611.28483 v2 (текущая страница): аннотация говорит о 82 написанных модулях и росте балла BIG-Bench Hard с 20 до 83; разделы 1-9 (8 Limitations, 9 Conclusion, Availability называется «Code and data availability»); версия v1 остаётся доступной по arxiv.org/html/2611.28483v1 (HTTP 200).
Прочитано АДМ для сверки пересказов: 2611.31271, Приложение B.1: «most disagreements arise from papers that use CoT within their methods» и «Of the 10 papers GPT-4o labels L3/L4 but the annotator does not, 9 are labelled L0 by the annotator for this reason»; Приложение D: «falls outside the scope of this work». 2611.33162, раздел 7: «part of this gap may be perceptual rather than inferential»; раздел 8 содержит пункт «The discovery finding rests on one mechanism.» 2611.31511, раздел 5.3: «the action expert shows the largest gap between domains, but also higher variance» и объяснение шума первым из десяти шагов flow-matching; абзац «Limitations.» находится в разделе 7 Discussion. 2611.31442: «These absolute counts are small and the observation is correspondingly limited.»
Состояние: файлы не создавались и не менялись, ~/card_check/ не менялся.

### Независимая проверка пересказов в CARDS_en.md и дочитывание статей (18-21.12, АДМ MS 36-40 и внешний чат)
Повторная проверка АДМ (18.12, отчёт MS 38; первый запуск MS 36 остановился на разборе названий полей с пояснениями в скобках, блок исправлен): HEAD docs 9b2ee4a, sha256 CARDS_en.md cf2e034ac510f8a1be290ccc85beb0dafbdfd0c97fcc730744f817c0558e5eee; 10 GET к arxiv.org; цитаты Claims и Limitations 35 из 35 FOUND (33162: 9, 31442: 5, 28483 по v1: 6, 31511: 7, 31271: 8); числа: нулевых вхождений нет; штампы и License html совпали с Passport (28483 по адресу v1: v1 21 Nov 2026); фразы из Comments найдены на страницах abs; Submission history по статьям: 33162 v1 02.09 и v2 28.11; 31442 v1 23.11; 28483 v1 21.11 и v2 09.12; 31511 v1 23.11; 31271 v1 08.11. Замечено: в Passport 28483 не указана категория cs.LG.
Независимая проверка внешним чатом (назвался GPT-6; результат принёс Архитектор 21.12, дата самой проверки в ответе не указана): файл карточек определён по содержанию (первая строка, пять заголовков, фразы «THIS CARD DESCRIBES VERSION v1 ONLY» и «Versions on arXiv (abstract page, checked 16.12.2026)»); просмотрщик чата показал 83 строки вместо 78 (разные программы считают строки по-разному), прежний контроль по числу строк убран из промпта; пять статей открылись полностью (28483 по v1). Пункты Claims и Limitations (атомарные утверждения): 63 пункта, совпадает 53, неточно 10, не совпадает 0, не найдено 0; по статьям: 33162 11/3, 31442 9/0, 28483 v1 13/3, 31511 10/1, 31271 10/3. Главные замечания: 31511 пункт 3 (картина ошибок против картины репрезентационных разрывов), 31271 пункт 3 (причина расхождений относится к аннотатору), потеря оговорок авторов в 33162 и 28483, неполное описание выборки в 31271. Не удалось проверить: страницы проектов (33162, 31511), публикация в сборниках.
Дочитывание АДМ (21.12, отчёт MS 40, 4 GET к arxiv.org/html): 33162 раздел 8 Limitations целиком (длина 2014 знаков; в нём «The two newer models in Section 6 separate from the earlier three on both solves and action progress», «Under the baseline protocol the same models recorded 27 pooled solves of 45 on held-out mazes», «We did not measure how performance changes as that window grows», «We did not ablate this»); 31271 раздел 4.1 (длина 5223 знака; правила отбора: резюме содержит «chain-based reasoning», «CoT» или «chain-of-thought», не менее 8 страниц, 1000 самых новых с 2024-04-30 по 2025-06-05; фрагменты ограничены 12 000 знаками; статьи без IET-лексики получают L0 без обращения к модели); 31511 раздел 5.1 (длина 1918 знаков; для Spatial и Object средние корреляции 0,73 и 0,82; для Goal и LIBERO-10 «no clear emerging behavioral pattern»); 28483 v1: штамп v1 21 Nov 2026, Abstract длиной 3325 знаков (шесть подзадач BBH, 100,0% на непройденных длинах закрытого теста, LoRA не выше 2,1%, 4 из 45 модулей с побочными эффектами).
Состояние: файлы не создавались и не менялись, ~/card_check/ не менялся.

### Английская версия сайта: проверка и локальная сборка (22.12, АДМ MS 46 и MS 50)
Проверка CARDS_en.md (22.12, отчёт MS 46): HEAD docs 8a6a722, sha256 CARDS_en.md ed8d5f75dcfe8ccf824944a730442f6605b4fc1ca7708933bb8336a9eedf0377; 10 GET к arxiv.org (5 abs, 5 html, 28483 по адресу v1); цитаты Claims и Limitations 54 из 54 FOUND (33162: 15, 31442: 5, 28483 по v1: 14, 31511: 8, 31271: 12), из них 20 добавленных 21.12 все найдены; числа: 73 токена, нулевых вхождений нет (в том числе 0.0052 и 194 для 31442, 15,845 и 35.01 и 2.1% для 28483, 0.73 и 0.82 для 31511, 12,000 и даты выборки для 31271); версии, штампы, License и Comments совпали с Passport; номера и названия разделов найдены (33162: 5.4, 6, 7, 8; 31442: 6.7, 7.2, 7.3; 28483 v1: 7 Limitations, 8 Future work; 31511: 4, 5.1, 5.2, 5.3, 6, 7 и абзац Limitations в разделе 7; 31271: 1, 4.1, 4.1.1, 4.1.2, 6.1 A Prioritised Research Programme, 6.2 More Open Problems, 7 Alternative Views and More Discussions, B.1, B.2, Appendix D).
Локальная сборка (22.12, отчёт MS 50): каталог ~/site_build_en/ (build_en.py sha256 53bde011c15b69b9f6ef8ea710c9b691c84983f70a5761cd02b0de2d13cf656d, 21562 байт; не импортирует русский build.py; style.css совпал с русским, sha256 57bc80324f42dba61e567bf15b6e2e1869d8ba3e44eded7e120f915caf29a3e1). Входы: CARDS_en.md ed8d5f75..., GUILD_CHARTER_en.md 87977cb647b49b3582a4396d85189cb7fe0ed4af558dabeaa12ae067e48f0782 (14 строк). Создано 15 файлов в ~/site_build_en/public/ (index, about, rules, 5 карточек в html и json, feed.xml, style.css); в каждой карточке опубликовано 8 полей из 9 (поле «Relevance to MAIA» не публикуется); число пунктов Claims 4, 3, 5, 5, 4 (в порядке 33162, 31442, 28483, 31511, 31271); у 28483 подпись «all about v1» под заголовком Claims. Заголовки разделов карточки: Passport, People, Artifacts, Claims, Limitations, Source of the text, Not verified, Corrections. Проверки: JSON, XML, HTML валидны; 35 внутренних ссылок ведут на существующие файлы; сканирование: адреса почты 0, utm_ 0, служебные слова (Relevance, Architect, DECISIONS, CONCEPT, CARDS_en, CARDS_stage1, maia-probe, maya, MAIA, chat_id, proton, password) 0, кириллица 0; «ADM» 4 вхождения как часть слова «README.md», «token» 2 вхождения как часть слова «tokens» в цитате; 12 уникальных внешних ссылок вернули 200 (DOI архива Zenodo ведёт на zenodo.org/records/24345474). Выкладки не было, русский сайт и каталоги ~/site_build/, ~/site_deploy/ не менялись, wrangler не запускался.
Шаг F (MS 50): статья 2611.31442, раздел «6.7 Robustness to rewording (Legal)» длиной 2643 знака: переформулирование проверено только на домене Legal; 194 из 299 случаев допускают безопасное переписывание; при совместном переформулировании запроса и корпуса HitC@10 0,9845 и HN@10 0,0155 (3 из 194) против 0,0052 (1 из 194) на обученных формулировках; при переформулировании только запроса HN@10 0,0052 (1 из 194), HitC@10 0,7938 для поставляемой линзы; улучшенная линза 0,8763 на формулировке v1 (она в её обучающем наборе), на формулировке v2: поставляемая 0,8093, улучшенная 0,7784; в 7.2 сказано, что качество каскада Cell B приведено только для Legal. Не проверено: остальные домены.
Состояние: файлы не создавались и не менялись (кроме каталога ~/site_build_en/), ~/card_check/ не менялся.

### Заметка о сбое скоринга 20-22.12 (со слов АДМ в отчёте MS 46; полный отчёт аудита MS 43 КОНЦЕПТ не получал)
Analyzer (wLhFlkvOR4skwPQo), модель nvidia/nemotron-3-ultra-550b-a55b:free, провайдер Nvidia, резервной модели нет. По заметке АДМ: с 20.12 03:45 по 21.12 17:00 провайдер отвечал 400 Bad Request («DEGRADED function cannot be invoked»), с 21.12 18:15:57 по 22.12 01:00:51 отвечал 404 Not Found; за 20.12 и 21.12 в incoming_messages 0 оценённых статей; в executions n8n за 20-22.12 534 item-ошибки BODY_ERR_ERR_BAD_REQUEST; ранее отмечены 503 (15.12), 502 (18.12), 520 (21.12) и openalex_enrich 504 (14.12); к утру 22.12 до 05:30 UTC скоринг восстановился (после 25 ошибок до 01:00:51 получено 90 успешных ответов: 69 relevant, 21 irrelevant); failures выросла с 44 строк (max id 65 на 12.12) до 85 строк (max id 243 на 22.12). Причина у провайдера не установлена, решение о резервной модели не принято (предыдущий такой простой: 20-26.10, RUNTIME.md «Простой 20-26.10 и смена модели»).

### Проверка чисел 2611.31442 и версий статей (24.12, АДМ MS 53)
HEAD docs 49c68c0, sha256 CARDS_en.md 6496af31d52a8ae669c2c95a53de037f275c827b594be52e14cec6a65c3e0b89. Числа пункта 3 карточки 2611.31442 (0.9845, 0.7938, 0.8093, 0.7784, 299, 194, 0.0052) найдены в разделе 6.7; соответствие каждого числа сказанному в пункте отмечено АДМ как его оценка по тексту. Последние версии на arXiv: 2611.33162 v2, 2611.31442 v1, 2611.28483 v2 (карточка описывает v1), 2611.31511 v1, 2611.31271 v1. Запросов к arXiv 7 вместо 6: повторный GET из-за попадания поиска на оглавление, по отчёту АДМ согласован с Архитектором. Файлы не создавались и не менялись.

### Траектория цитирований, проба связей, прогнозы вперёд (26.12, АДМ MS 57, 60, 63)
Только чтение БД и OpenAlex; рабочая система не менялась. Файлы в ~/trajectory_test/.
Траектория: все строки paper_entities с enriched_at 07-12.10 (2640), найдено по DOI 2510. Рост cited_by_count у 1144 (45,58%), без изменений 1365, уменьшение 1; второй замер: среднее 1,37, медиана 0, максимум 102. Рост по оценке модели: score >= 7: 487 из 835 (58,32%); 5-6: 108 из 257 (42,02%); <= 4: 212 из 558 (37,99%); без оценки 337 из 860. Оценки почти все старой модели. По правилу, заданному заранее (>= 10%), «траектория есть». Из 130 ненайденных по DOI проверены 20: все найдены по paper_id, DOI сменился на издательский. У найденных: авторы 100%, организации 85%, primary_topic 100%; организаций 1338 (в 2 и более статьях 548), авторов 11258 (835). result.csv sha256 1559e5536b8f89ac3e6537e0f64258616effb92ee5fc165a02434eabeb070544.
Проба связей (MS 60): деление по pubDate, test с оценкой старой модели n=958; AUC оценки 0,5855, оценки с числом авторов и историей организаций, авторов и темы 0,6456; разность +0,0600 (95% ДИ +0,0298..+0,0902). Изъяны задания КОНЦЕПТ: число авторов смешано с историей; 141 строка test взята по объявлениям replace/cross; история train использует цитаты, которых в день выхода статьи test не было. dataset.csv sha256 7faa9242bc5d83d6a525abf79d870092ecaa29a88557f37ae001bb9c7bd0f226.
Перепроверка (MS 63, часть A), без 141 строки, n=954: AUC: оценка S 0,5867; число авторов N 0,5839; S+N 0,6150; S+N+история 0,6456. Разность истории сверх S+N +0,0306 (95% ДИ +0,0066..+0,0552), по правилу (>= 0,02 и нижняя граница больше 0) «история добавляет». cs.AI 0,6350 и 0,6525, cs.LG 0,5590 и 0,6438. Проверка остаётся ретроспективной.
Прогнозы вперёд (MS 63, часть B): 2403 статьи (enriched_at с 12.12, cited_by_count 0 на 26.12), из них 636 с оценкой новой модели; исключено 270 уже процитированных, не найдено 9. Файлы ~/trajectory_test/forward/: predictions.csv sha256 c59a44ca361207163802cf26074fdb77f5a6e4a86940865d72888697aeac3c98, rule.txt sha256 c61fb7ab80b47402176acc5abe7994599c0a5d5a916de3943e3f78e64f2c6477. Правило (дословно из rule.txt): Проверка не раньше 2027-03-06. Исход: cited_by_count >= 1 в день проверки. Если статей с оценкой не меньше 300: история добавляет, если AUC(H) - AUC(M) >= 0.02 и нижняя граница 95% интервала больше 0. Иначе то же правило для AUC(E) - AUC(N) на всех статьях. Прочие числа описательные.
Повторный тест цитирований на выборке 205 (план 25.12) не выполнялся.

## ДРУГИЕ ИСТОЧНИКИ
 
Telegram forwarder — реально работают 2 из 7 каналов:
  cointelegraph — работает (crypto, не остановлен)
  coingecko     — работает (Telegram-путь; n8n-путь остановлен)
  AnthropicAI, LangChainAI, huggingface, whale_alert, coindesk —
    НЕ работают, причина не установлена для большинства.
Решение Архитектора: не трогать до Шага 3 плана перестройки.
Побочный баг: last_id в buffer_reader() не персистится.
 
## ЭНДПОИНТЫ (maia-core-v2)
 
/health, /upload (защищён X-API-KEY), /resonance, /scoring_prompt,
/dashboard
 
🔴 ЗАБЛОКИРОВАНЫ (I14, 2026-10): /mcp, /mcp/v1, /process, /files —
все возвращают 503, тела функций не удалены.
 
АУДИТОМ ФАНТОМОВ (2026-10-01) установлено:
  — /mcp/v1 (maia_query) обходил остановку notify_news_loop(),
    рассылая уведомления score≥6.
  — /mcp и /mcp/v1 писали в agents без аутентификации.
  — /process не вызывался легитимным потребителем, тратил квоту.
  — /files отдавал список файлов без проверки.
Все четыре заблокированы до появления механизма аутентификации.
 
⚠️ /health отдаёт "telegram":"active" независимо от реального статуса
потока — известная проблема, не исправлена.
 
## БАЗА ДАННЫХ
 
Host: maia-db:5432 · DB: maia_memory (45 MB) · User: maia_user
Postgres 15.17.
 
8 таблиц, 1 схема, FK нет (архитектурное решение), 2 триггера (оба
подтверждены живыми: trg_fill_norm_text, trg_updated_at), 2 функции.
 
  incoming_messages — снесена 19.09 (TRUNCATE, исключение из I2), новый
                       поток с 21.09. 8950 строк на 02.10; актуальное
                       число не снималось. Текст хранится в raw_text
                       (НЕ в content). Структура для arxiv:
                       arxiv_id = substring(meta->>'url' from
                       'abs/(.+)$') (meta->>'url' вида
                       https://arxiv.org/abs/NNNN.NNNNN, без vN);
                       title MAIA = split_part(raw_text,' — arXiv:',1);
                       meta-ключи: category, groq, pubDate, url; даты
                       подачи статьи в данных нет, только pubDate
                       рассылки. Announce Type в потоке: new, cross,
                       replace, replace-cross (на 06.10: new ai 1315,
                       lg 1873); replace/replace-cross относятся к
                       старым статьям. Для matching только new.
                       Данные тома Postgres до TRUNCATE сохранены в
                       L3-бэкапе (backups/20260919_020953_pre_crypto_removal/
                       volumes_backup.tar.gz), восстановимость не
                       проверялась.
                       sequence incoming_messages_id_seq — не проблема
                       (следствие TRUNCATE без RESTART IDENTITY, дубли
                       по idx_unique_norm_text тратят nextval()).
  scoring_prompts    — v1.0 активен, 1 строка
  resource_ledger    — 10 строк. Ручной журнал, без кодового
                       потребителя.
  architect_decision_log — 6 строк. Тот же статус.
  failures            — 23 строки (id 1–26; id 14, 18, 24 в
                       текущем выводе отсутствуют, причина не
                       расследована). Исторические (по выводу SELECT
                       от 08.11): id 1 — human_reject, 23.02;
                       id 2 — test error from hooks, 06.05,
                       провайдер не указан; id 3 — _rescore_suggest
                       (uuid = integer), 06.05, провайдер не указан,
                       по AUDIT_2026-07 — ошибка /challenge; id 4 —
                       test (РЧ1), 04.09; id 5 — forwarder, 27.09.
                       id 6 — тест (ENOTFOUND api.openalex.invalid);
                       id 7–13 — openalex_enrich и forwarder
                       09.10–21.10. id 15 — analyzer_openrouter,
                       ENOTFOUND openrouter.invalid (тестовая по
                       домену). id 16, 17 — 29.10, analyzer_parse,
                       «Service temporarily…» — журнальные I6 (см.
                       «АРХИТЕКТУРА СКОРИНГА», «I6 в Analyzer»).
                       id 19–25 — 01.11: analyzer_parse (19, 23, 25),
                       analyzer_openrouter (22, EAI_AGAIN), forwarder
                       (20), openalex_enrich (21). id 26 — 09.11
                       20:35:15, analyzer_parse, «Body error: A Timeout
                       Occurred» (до PUT v3). id 34 — 14.11,
                       test_collector (временный TEST workflow; см.
                       «MAIA Error Logger и errorWorkflow»). id 40 —
                       15.11 16:52:25, analyzer_openrouter, Node
                       error: 503 (Nvidia overloaded); id 41 —
                       15.11 20:15:20, openalex_enrich, getaddrinfo
                       EAI_AGAIN api.openalex.org. Далее по
                       отчёту АДМ MS 535 (26.11), id 42–60:
                       id 42 openalex_enrich 17.11 11:15 (EAI_AGAIN
                       api.openalex.org); id 43 analyzer_openrouter
                       17.11 11:15 (EAI_AGAIN openrouter.ai); id 46
                       digest_send 17.11 11:30 (The DNS server
                       returned an error); id 49 openalex_enrich
                       17.11 12:00 (EAI_AGAIN); id 50
                       analyzer_openrouter 17.11 12:00 (EAI_AGAIN);
                       id 51 digest_send 17.11 12:00 (DNS server
                       returned an error); id 59 analyzer_openrouter
                       17.11 22:50 (503 Nvidia overloaded); id 60
                       openalex_enrich 18.11 14:00 (504 Gateway
                       timeout). Сборщиков (arxiv/github) нет.
                       Остальные id между 42 и 60 в отчёте не
                       показаны — НЕИЗВЕСТНО. 17.11 — серия DNS-
                       ошибок (пять записей подряд), причина не
                       устанавливалась. max id 60 на 26.11 по
                       отчёту АДМ; число строк не измерялось. На 04.12 и 12.12: 44 строки, max id 65 (id 62 отсутствует), новых записей после 04.12 нет (срез 12.12).
                       Наблюдение по запуску 28806
                       (15.11 23:00 UTC, error): в failures ничего не
                       появилось, причина НЕ установлена (хост
                       выключался в момент запуска; гипотеза «таймаут
                       модели» не подтверждена). Решение — наблюдать.
                       Схема по факту: id serial,
                       action_hash text NULLABLE + UNIQUE, provider
                       text, error text, context JSON (НЕ jsonb),
                       timestamp without time zone default now().
                       id 6 — тестовая (ENOTFOUND api.openalex.invalid),
                       остаётся навсегда (I2). id 7 — 09.10 20:45,
                       openalex_enrich, 504 Gateway timeout, штатная
                       обработка. id 8-12 (11-21.10) — openalex_enrich:
                       EAI_AGAIN ×2, 504 ×2, 503 ×1 — штатная обработка
                       ответов OpenAlex. id 13 — 21.10 13:33:57,
                       provider forwarder, ошибка "buffer_reader loop:
                       Connection to Telegram failed 5 time(s)", context
                       {"function": "buffer_reader_loop"}. forwarder.py
                       пишет в failures (INSERT INTO failures, стр. 51);
                       mtime файла 2026-09-04 12:27:58.
                       ✅ I6 для трёх сборщиков (arXiv cs.AI, cs.LG,
                       GitHub Trending) — с 15.11 ошибки запусков
                       пишутся в failures через «MAIA Error Logger»
                       (errorWorkflow); HackerNews выключен, CoinGecko
                       неактивен. Пустой ответ источника без ошибки не
                       ловится. У Analyzer свой журнал ошибок внутри,
                       errorWorkflow не прописан.
  agents               — 4 строки (3 тестовые + след audit-rch20).
                       Удалять нельзя (I2). pubkey всегда NULL.
  event_chain           — 0 строк. Таблица существует, код её не
                       использует (задел).
  paper_entities         — 5485 строк на 26.10 (было 2444 на 12.10; первая запись 07.10:
                       8 строк; далее workflow). Колонки: paper_id text
                       PK (короткий id OpenAlex, W...), arxiv_id text,
                       title text (OpenAlex), cited_by_count integer,
                       venue text, first_seen_at timestamptz NOT NULL
                       default now(), enriched_at timestamptz (now() в
                       момент INSERT), arxiv_id_source_hint text
                       (nullable, смысл не установлен, не используется,
                       NULL у всех строк, под свои признаки не
                       занимать). Индекс idx_paper_entities_arxiv_id
                       UNIQUE (arxiv_id) WHERE arxiv_id IS NOT NULL. FK,
                       CHECK, триггеров нет. Один замер на статью, без
                       перезаписи. Бэкапы: backups/20261007_pre_paper_
                       entities_insert/, backups/20261007_pre_openalex_
                       enrich/.
 
resonance_trust, virtual_credits — физически НЕ СУЩЕСТВУЮТ. STACK v10.5
(архив) называет их "реализованными".

### pulse_log и pulse_config (созданы 01.11.2026)
Созданы 01.11 скриптом ~/pulse_apply.py v8
(sha256 3c8065966daec780b36836f790760326798c603a59e207cb25ff43b5ed8eb842,
395 строк, 19918 байт), применён Архитектором. L3-бэкап:
backups/2026-11-01_pre_pulse/ (дамп maia_memory.dump 11962097 байт,
sha256 ebbef018ccbb226e2a7b5143ad0bd73c5faadb4a9f907730bbc5bc432164bbc1;
9 workflow в workflows/; SHA256SUMS; секретов 0).
pulse_log: 6 колонок, 3 ограничения; статус pending|sent; UNIQUE(d).
На момент запуска 28177 (09.11) — 1 строка sent (d=2026-11-06);
дальнейшее не измерено.
pulse_config: 4 колонки; telegram_chat_id — длина 10 (значение в
документы не вносится, I7).

digest_log: 8 колонок, 2 CHECK, UNIQUE (article_id), индексы по d и
status; на момент запуска 28209 (10.11) — 15 строк sent
(d 2026-11-10, kind top), pending 0; дальнейшее не измерено.

FK — ни одного. UNIQUE — agents(agent_id), failures(action_hash),
incoming_messages(md5(norm_text)), paper_entities(arxiv_id) WHERE NOT
NULL.
 
⚠️ Журнал maia-db содержит тексты абстрактов arXiv из упавших запросов
(60 совпадений широкого шаблона). Возможно, упавшие INSERT продолжаются.
Не расследовалось.
 
## УВЕДОМЛЕНИЯ
 
notify_news_loop() — ОСТАНОВЛЕН (22.09.2026, обратимо, вызов
закомментирован в nc_core.py). Причина: фокус на entity-слое.
✅ Обход через /mcp/v1 устранён 01.10: Telegram не получает сообщений
ни одним путём.
До остановки — @maia_notifier_bot, порог score ≥ 8, подтверждён
end-to-end (14.09), до ~50 сообщений/день (19.09).
⚠️ Расхождение не расследовано: mtime nc_core.py — 19.09, документы
датируют комментирование 22.09.
Замена — ежедневный дайджест (Шаг 2 плана перестройки): условие
«до готовности entity-слоя» снято 27.10 (DECISIONS.md); запуск не
санкционирован, предпосылки в ROADMAP.md, Шаг 2.
tg-001 удалена окончательно (19.09).
 
## SCORING
 
Prompt v1.0 активен в scoring_prompts.
Резерв: /home/shaen/maia_project/scoring_prompt_v1.0.txt
 
## ENTITY-СЛОЙ (Шаг 3 плана перестройки)
 
Enrichment-источник: OpenAlex (заменил Semantic Scholar, 21.09).
Без ключа/формы/одобрения.
⚠️ ЛИМИТ: 1000 кредитов/сутки (x-ratelimit-limit 1000), 1 запрос =
1 кредит. Прежняя цифра "100 000/сутки" из документации замером НЕ
подтвердилась. Пакетный фильтр doi:a|b|c на до 25 DOI = 1 кредит;
порядок результатов не совпадает с порядком запроса, привязка только
по doi. Пакеты >25 и предел URL не измерены. Без mailto лимит не
изменился. Заголовки лимита из n8n не измерены.
mailto: в workflow НЕ передаётся (решение Архитектора). MAIA_EMAIL
(.env) в n8n не трогать.
⚠️ Аномалия: пакет из 25 DOI возвращает посторонние работы (не
arXiv), пакет из 5 — нет; найденные не теряются; workflow отбрасывает
посторонних привязкой по doi. Причина не измерена.
 
Метод matching (только для свежих id потока, Announce Type = new):
  GET /works?filter=doi:https://doi.org/10.48550/arxiv.{ID}
Строгий формат: полный DOI URL, arxiv строчными, без vN. Bare DOI и
/works/doi:{...} не работают. Title-поиск ненадёжен.
⚠️ На СТАРЫХ id (напр. 1706.03762, 1810.04805) DOI-метод даёт count=0:
препринт хранится как location внутри "склеенной" записи с чужим
doi/title/year. Для старых работает filter=locations.landing_page_url:
http://arxiv.org/abs/{ID} (https даёт 0); для свежих наоборот. Для
текущего потока ограничение не блокирует.
Расхождение title MAIA vs OpenAlex запись не блокирует (случай
2609.22107); пишется title OpenAlex.
 
Состояние на 12.10: paper_entities 2444; new старше 7 суток 3164,
обогащено 77,2%; остаток кандидатов в окне 710; старше 21 суток без
записи 10 (все pubDate 21.09), обогащено 37. Контрольная выборка 50 id
(pubDate 21-28.09): найдено 0 из 50 при двух замерах (09.10 и 12.10),
"найдено позже" = 0 (без контроля метода в замере Б). Причина
ненахождения не измерена. Доля привязки в тестах нестабильна (84%,
56%, 81%).
Приток new ~380/сутки. Статьи 29.09 (486 в остатке на 09.10)
достигают границы 21 суток ~20.10.
Повторный замер остатка и потерь — выполнен 26.10 (см. ниже).

Состояние на 26.10: paper_entities 5485 (+3041 с 12.10); new старше
7 суток 6194, обогащено 5412 (87,4%; было 77,2%); остаток в окне
7-21 суток 302 (было 710); старше 21 суток без записи 483 (прирост
473 с 12.10, из них 418 по pubDate 29.09-02.10; остальные 55 с
pubDate 22-28.09 вышли из окна уже после 12.10).
Контроль метода (DOI-запрос без mailto): 5 из 5 заведомо найденных;
из 25 выпавших найден 1 (2609.22554). Вместе с замером 12.10 (0 из
50): найдено позже 1 из 75. Причина ненахождения не измерена; вывод
осторожный — «не найдено при методе, работавшем до этого».
Аномалия пакета 25 DOI (посторонние работы в ответе, 13 из 14)
повторилась; на результат не влияет (привязка по doi); отдельный
замер с пакетами по 5 не срочен.
Темп (косвенно по enriched_at, n8n API не запрашивался): 6 суток
из 15 почти нулевые (17, 18, 20, 22, 23, 24.10); причина — ПК
Архитектора выключен (со слов).
Решение, предложение КОНЦЕПТ (подтверждения нет): журнал попыток
не строить; LIMIT и окно 21 сутки не менять.

### Полезность entity-слоя (измерено 26.10)

Один замер (paper_entities, n 5649): cited_by_count ненулевой у
3 статей (0,1%), медиана 0, p90 0, максимум 71; в возрастных
бакетах 11-14 и 15-21 суток все значения 0; venue не arXiv и не
NULL у 4 из 5649; связь с оценкой модели: n 3429, ненулевых
cited 0, корреляция не определена. Разбивка по возрасту содержит
дубли от join с incoming_messages, на доли не влияет.

Тест траектории: выборка 200 статей (enriched_at 07-12.10,
setseed 0.42), повторно найдено 199, рост cited_by_count у 0,
интервал между замерами 14-19 суток, 8 запросов к OpenAlex. По
правилам, заданным заранее: часть 1 «один замер почти пуст»
(доля ненулевых меньше 10%), часть 2 «при этом интервале
траектории нет» (рост меньше 10%).

Поля OpenAlex (25 статей, 1 запрос, найдено 25 из 25):
authorships 100%; хотя бы у одного автора institutions 76% (19
из 25); primary_topic, topics, concepts, open_access 100%;
referenced_works_count в ответе есть, значения 0 у всех;
language заполнен у 1 из 25 (4%); поля author.cited_by_count в
ответе нет.

Не измерено: месячная динамика cited_by_count (срок наблюдения
2-3 недели); причина ненахождения 1 статьи (2609.24250) при
повторном замере. Список выборки 200 удалён вместе с временными
файлами (по отчёту АДМ); повтор возможен по критерию выборки,
воспроизводимость порядка не гарантирована.
Решение: см. DECISIONS.md, запись proposed.

### Тест цитирований 26.11 (первая проверка по плану «Порядок развития»)
Тест назначен решением Архитектора 14.11.2026 (DECISIONS,
«Порядок развития Майи»); срок в плане был 25.11, фактически
выполнен 26.11.2026.

Правило, заданное заранее: разница долей ≥ 10 п.п. — «сильный
сигнал», 5–10 п.п. — «слабый», < 5 п.п. — «сигнала нет».

Выборка: ~/citation_test/sample_2026-11-26.csv — 205 строк
(100 high + 100 low + 5 control), setseed 0.47, 23773 байт,
права 600, sha256 4f42c8b701d00cd26891b11dad66f3db4fca6c32daea848b50a0012e5b2aa61c.
Источник: paper_entities 07.10–20.10 — всего 4229; skip 1982
(нет score или status=score_failed); high (score ≥ 7) 1117;
low (score ≤ 4) 715; mid (5–6) 415.
Запросы: 9 пакетов по 25/25/25/25/25/25/25/25/5, все HTTP 200,
повторов не было; x-ratelimit-remaining 991 → 983. Найдено 196
из 205, не найдено 9.
Результат: ~/citation_test/result_2026-11-26.csv — 25227 байт,
600, sha256 5ecaae06785910ec7aaa2b322ba9d212bce0bbbbbc0ba49b27d8d74765df6020.
Файлы не удалять: повтор 25.12 на тех же статьях.

Результат по группам: high n 95 — ≥ 1 цитата у 25, доля 26,3%,
mean 0,91, median 0, max 22; low n 96 — ≥ 1 у 21, доля 21,9%,
mean 0,29, median 0, max 3; control n 5 — ≥ 1 у 4, доля 80,0%,
mean 17,6, median 4, max 78. high − low = 4,4 п.п.
По правилу: «сигнала нет» (4,4 < 5 п.п.). Результат слабый;
вывод «оценка бесполезна» не следует.

Внутри cs.AI: high = low (28,6% и 28,6%). Внутри cs.LG:
high − low = 2,0 п.п. Монотонности нет: score 0 (31%) выше
score 4 (16%) и score 7 (21%).

Ограничения: 201 из 205 статей — оценки старой модели
(super-120b; updated_at < 2026-10-26 21:21:54), тест фактически
про старую модель. Контроль метода: 5 из 5 найдено, но у 2 из 5
cited_now < первого замера — числа теста сомнительны; причина
не установлена (гипотеза — завышен первый cited_by_count в
paper_entities). В низкой группе нет score 2 и 3, причина не
проверена. Причина отсутствия монотонности — гипотеза (малая
выборка).

Оценка КОНЦЕПТ (мнение, не факт): 4,4 п.п. на 95–96 статьях в
пределах шума; медиана цитат 0 в обеих группах (7–10 недель
мало); среднее high выше low из-за одной статьи с 22 цитатами;
контроль метода (5 максимальных первых значений) выбран
неудачно; для решения о двухуровневом LLM тест ничего не даёт.

Предложения КОНЦЕПТ к повтору 25.12 (proposed, подтверждения
Архитектора нет): та же выборка и те же файлы; контрольной
мерой — доля уменьшений по всей выборке, а не только по 5
максимальным; отдельный тест текущей модели на статьях с
enriched_at после 27.10.

paper_entities на 26.11 — 9341 строка, max enriched_at 26.11
18:45 UTC (в разделе БАЗА ДАННЫХ запись «5485 на 26.10»
остаётся как история).

### Разведка полного текста и данных статьи (28.11)
Полный текст через https://arxiv.org/html/{id} получен у 16 из 16
статей (10 свежих 2611, 6 старых 2610, Announce Type new), без
перенаправлений, 0.20–0.34 с на запрос; 429 и 5xx не встречались.
Использовались пауза не меньше 4 секунд и User-Agent
"maia-research-probe (read-only, low volume)". Таблицы и формулы
читаются (теги table и math); вырезание Introduction по заголовку
без доработки не универсально. Условия правил arXiv для HTML-страниц
НЕ проверены (проверялись только условия API: раз в 3 секунды).

Авторы: по OpenAlex данные есть у 9 из 10 (41 автор, ORCID 17,
организация 33). Шапка статьи разбирается чисто у 5, частично у 2,
не разобрана у 3 (разметка LaTeXML не стандартная). Расхождение
2611.33162 (пятый автор Hangliang Ren в шапке, Hongda Ren в
OpenAlex) не разобрано.

Ссылки: явно «СВОЯ» (по фразам вокруг) у 2 из 10 статей; 26 из 33
ссылок попали в «НЕЯСНО», потому что ссылки стоят в References;
правила нужно дополнить.

OpenAlex: статья 2611.33160 найдена по landing_page_url и
title.search, но не по arXiv-DOI (у неё журнальный DOI
10.59717/ipj.aiplus.2026.100010 — факт). Гипотеза КОНЦЕПТ: часть
«ненайденных» в enrichment объясняется тем же; не проверено.

digest_log: 19 выпусков с 2026-11-10 по 2026-11-28; до 10.11
выпусков нет. payload — 6 ключей (title, score, url, source,
article_id, kind), у всех 280 строк, все string/number,
персональных данных нет. chat_id и from_user в arxiv_cs_ai,
arxiv_cs_lg, github_trending пусты (NULL).

Состав топ-15 дайджеста по дням, cs.AI/cs.LG: 21.11 11/4; 22.11
14/1; 23.11 15/0; 24.11 15/0; 25.11 14/1; 26.11 13/2; 27.11 12/3.
cs.LG почти исчез из топа — см. ИЗВЕСТНЫЕ ПРОБЛЕМЫ.

Классификация полей для публикации:
ПУБЛИЧНО: raw_text (название и аннотация arXiv; name и описание
GitHub), received_at, source, meta.url, meta.pubDate, meta.category,
meta.language, meta.name, meta.stars, meta.topics.
ВНУТРЕННЕЕ: meta.groq (score, reason, tags, rescored), status,
notified, digest_log.status.
ЗАПРЕЩЕНО: chat_id, from_user.
 
## WATCHDOG
 
Активен:   watchdog.sh · systemd-таймер (maia-watchdog.timer) · каждые
           5 мин · автоматически поднимает упавшие контейнеры
Отключён:  watchdog.py.disabled
Cooldown:  CONTAINER_ALERT_COOLDOWN=900
Grace:     180с после старта
STATE_DIR: /home/shaen/maia_project/.watchdog_state
⚠️ Telegram-уведомления watchdog не настроены — алерты нигде не видны
Архитектору, только в watchdog.log.
⚠️ Groq-логика внутри watchdog.sh (check_groq_failures) — живой код,
ни разу не срабатывал, фантом, кандидат на удаление.
⚠️ maia_project/watchdog.sh и watchdog_new.sh ("v2") существуют
параллельно рабочему sessions/watchdog.sh, нигде не подключены.
Решение не принято: внедрить v2 или архивировать.
 
## LIBRECHAT
 
Версия: v0.8.6-rc1 · MongoDB: Atlas M0 Free
🔴 ОСТАНОВЛЕНА (2026-10-01): вся группа (5 контейнеров),
RestartPolicy → no. Причина (MongoDB Atlas DNS ENOTFOUND) не
устранялась с 14.09. Данные в томах сохранены.
 
## GIT / .GITIGNORE
 
.gitignore создан 2026-05-31 (коммит af4739c), расширен 2026-09-12.
Покрывает: .env и .env.backup*, *.key, *.session, secrets/*,
**/credentials*, backup_*.json/py, wf_analyzer_*.json,
.watchdog_state/, dump_*.sql, *.deprecated_*, *.log, __pycache__/,
*.pyc.
⚠️ Секреты коммита af4739c (ab3fe96 и ранее) остаются физически в
.git/objects. Все найденные значения отозваны у провайдеров (ротация
29.09). Rewrite истории (BFG/filter-repo) — отдельная операция без
отката, не выполнялась.
 
## КОД — nc_core.py
 
Объём: 864 строки (после вырезания GroqAgent, 2026-10-02).
✅ Устранено АУДИТОМ ФАНТОМОВ: GroqAgent вырезан; slug и fallback-
порядок OpenRouterAgent исправлены; рассинхронизация ключей
meta->'groq'/'deepseek' устранена (nc_core.py:767,806 и
dashboard_patch.py).
 
⚠️ L14 (INVARIANTS.md): правка nc_core.py — только побайтово (open
rb/wb). Системный паттерн mojibake: 14 вхождений управляющего символа
C1 (0x98), двойное кодирование кириллической "И" на строках 66, 88,
105, 392, 632, 670. Решение "не трогать" принято явно (КОНЦЕПТ11);
полная чистка — отдельный вектор.
 
⚠️ Не вырезано: мёртвые константы GEMINI_API_KEY/DEEPSEEK_API_KEY,
/health-ветка (всегда "inactive"), ветка agent_type=='deepseek'.
Два бэкапа (backup_nc_core_20260801.py, nc_core_backup_scoring.py)
содержат DeepSeek-код — архивные. update_agent_metrics — осиротевшая
функция. Ссылки на утраченные версии: строка 270 "Resonance detector
v9.6", TODO на строке 665 про "stack v10.4 §4".
 
## DASHBOARD_PATCH.PY
 
Подключается через exec() на nc_core.py:704. ✅ Исправлено 2026-10-02:
meta.get('groq') or meta.get('deepseek') or {}.
⚠️ Не проверено: dashboard_patch.py берёт пароль БД из
POSTGRES_PASSWORD, nc_core.py — из DB_PASSWORD.
 
## КРИПТО-ВЕТКА (закрыта частично)
 
incoming_messages снесён (включая крипто-контент), CoinGecko (n8n-путь)
остановлен, Cointelegraph (forwarder-путь) работает — переносится на
Шаг 3 плана перестройки.
 
## ИЗВЕСТНЫЕ ПРОБЛЕМЫ (актуализировано 2026-10-26)
 
ХОСТ (инвентаризация 13.10; хост-ветка частично закрыта, см. DECISIONS.md):
⚠️ Тома Docker/Postgres и бэкапы — на одном старом HDD sdb (58510 ч,
   5121 включений, CRC 1332, 13 ATA-ошибок давних, data_checksums=off);
   копия бэкапов на Kingston — 11.11 (см. «Права на бэкапы»)
✅ Е. Копия бэкапов на другой диск — выполнена 11.11
⚠️ GDM suspend на экране входа (targets не masked) — отложено
⚠️ Kingston /mnt/shared смонтирован ro (fstab; прежний флаг
   «грязный» снят 11.11; на время копии диск включался на запись и
   возвращён в ro). Свободно 203G из 448G. Диск игровой, нужен из
   Windows.
⚠️ Б (GDM suspend), автозапуск при подаче питания, ИБП, перенос
   томов на SSD — отложены решением Архитектора; настройки GDM не
   менялись
⚠️ BIOS Restore AC Power Loss не измерен
⚠️ ИБП нет или не виден
⚠️ Темп enrichment 25-43 запуска/сутки из 96 — следствие простоев хоста
 
СИСТЕМА:
⚠️ Приток в очередь (700-2900 строк/сутки) превышает бюджет Analyzer
   (480/сутки) — решение принято, archived_unscored не реализован
⚠️ Telegram forwarder — 5 из 7 каналов не работают, не трогать до
   Шага 3 плана перестройки
⚠️ HackerNews — выключен 14.11 (hnrss.org отдаёт 502); при
   выключенном workflow ошибок не возникает, источник подключается
   другим путём отдельным решением
⚠️ I6 failures — Analyzer пишет в failures через свой журнал
   внутри; три сборщика (arXiv cs.AI, cs.LG, GitHub Trending)
   пишут через errorWorkflow; пустой ответ источника без ошибки
   не ловится; не проверены срабатывание журнала на реальной
   ошибке сборщика и запуск сборщиков по расписанию после PUT
⚠️ Нода «OpenRouter API»: не заданы timeout, retryOnFail, maxTries,
   onError (дефолты n8n); 29.10–01.11 пять записей analyzer_parse:
   id 16, 17 — «Upstream error from Nvidia: Service temporarily
   overloaded» (29.10); id 19 — «Internal server error»;
   id 23, 25 — «Service temporarily overloaded» (01.11);
   id 26 (09.11) — «Body error: A Timeout Occurred»
⚠️ Новая модель ultra-550b: нет данных по устойчивости за сутки и
   по лимиту free-модели (окно наблюдения ~1 ч 10 мин)
⚠️ cs.AI/cs.LG: hoursInterval=2 (не 15 минут), баг hours-триггера не
   переисследован
⚠️ /health отдаёт "telegram":"active" независимо от статуса
⚠️ mojibake в nc_core.py — L14 без срока
⚠️ watchdog_new.sh ("v2") — внедрить или архивировать
⚠️ Groq-логика в watchdog.sh — фантом
⚠️ maia-lab-sentinel — решение "архивировать" не выполнено
⚠️ LibreChat (5 контейнеров) остановлена, судьба томов не решена;
   portainer работает (04.12), назначение не определено
⚠️ notify_news_loop/mtime nc_core.py расхождение — не расследовано
⚠️ Watchdog: время восстановления варьируется (43с vs ~8 мин)
⚠️ Telegram-уведомления watchdog не настроены
⚠️ Git-история: секреты физически в .git/objects (отозваны)
⚠️ Lobsters заявлен в фокусе, не реализован — статус открыт
⚠️ DeepSeek API-ключ — фантом, закрытие аккаунта за Архитектором
⚠️ Расхождение переменных пароля БД (POSTGRES_PASSWORD vs DB_PASSWORD)
⚠️ Переименование Analyzer — SQLite n8n и systemd user не проверены
⚠️ Журнал maia-db содержит абстракты из упавших запросов — не
   расследовано
⚠️ Две версии maia_memory_migration.sql / _utf8.sql — sha256 не сверен
⚠️ Файлы НЕОПРЕДЕЛЁННОГО статуса: Dockerfile.core/.forwarder,
   maia_project/CLAUDE.md, sessions/uploads/
⚠️ Не измерено: БП, BootOrder-запись Ubuntu/Windows, таймаут GDM,
   рост БД/томов и пики, NVMe self-test, статус smartd, расход
   кредитов OpenAlex из n8n
⚠️ Ротация пароля БД не проводилась (AUDIT_2026-09, п. 9.4) —
   решение за Архитектором
⚠️ Сбор arXiv 29.10 проверен частично: один запуск, все 407 id
   уже в БД, потерь не обнаружено; проверка попадания статей,
   объявленных 29.10, не выполнена
⚠️ Дайджест — сообщение на английском (названия arXiv не
   переводятся; решение Архитектора 10.11, не задача)
⚠️ Окно пула дайджеста — 7 суток: при простое дольше недели
   статьи выпадают (не задача)
⚠️ Обрыв между отправкой и отметкой sent в дайджесте допускает
   один повтор сводки («хотя бы один раз»)
⚠️ Дайджест — cs.LG почти исчез из топа (состав по дням, см.
   «Разведка полного текста и данных статьи (28.11)»); причина
   НЕ установлена; гипотеза КОНЦЕПТ — очередь 2+1+2 оценивает
   cs.AI вдвое чаще, плюс оценки cs.AI в среднем выше; не
   проверено
 
ENRICHMENT (см. раздел ENTITY-СЛОЙ): причина ненахождения части
статей в OpenAlex, причина нестабильной привязки, причина посторонних
работ в пакете 25 DOI — не измерены; замер около 20-21.10.
 
ЗАКРЫТО (2026-10, АУДИТ ФАНТОМОВ — полный список → DECISIONS.md,
AUDIT_2026-09-ФАНТОМЫ.md):
  ✅ Analyzer: простой 54ч · cs.AI/cs.LG SQL-дефекты · "1 из 5" · 43%
     искажённых оценок · /mcp/v1, /process, /files · порт 8080 ·
     GroqAgent · slug OpenRouterAgent · dashboard_patch.py · квота
     OpenRouter · PGPASSWORD вне .env · I7 (ротация) · 5 fetch-веток
     Analyzer · sequence · event_chain · путь кода
  ✅ sudo: подтверждён полный root, пароль вручную (13.10)
  ✅ Первая живая запись в paper_entities и постоянный enrichment
     запущены (07-08.10)
  ✅ Вопрос "журнал попыток" закрыт: не строить (12.10)
  ✅ nc_glances: порт 61208 закрыт на 127.0.0.1 (16.11)
