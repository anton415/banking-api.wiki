# Урок M0.2 — Локальное окружение PostgreSQL

> Как сделать локальную PostgreSQL воспроизводимой, передать одну конфигурацию двум независимым процессам и безопасно управлять данными Compose-проекта.

Основа заметки: [Issue #2 — Configure local PostgreSQL environment](https://github.com/anton415/banking-api/issues/2), [learning checkpoint](https://github.com/anton415/banking-api/issues/2#issuecomment-5479229092), [implementation evidence](https://github.com/anton415/banking-api/issues/2#issuecomment-5513901094), [commit evidence](https://github.com/anton415/banking-api/issues/2#issuecomment-5514183060) и коммит [`b0cad25` — Add PostgreSQL configuration and dependencies for banking API](https://github.com/anton415/banking-api/commit/b0cad25e9751321150dbed2e27b2992bccf7ff2b).

Уровень, продемонстрированный в этой задаче: **Implement with guidance**. Настройка работает и проверена, но самостоятельное `Reason`-объяснение ещё остаётся целью обучения.

## За одну минуту

| Вопрос | Ответ |
|---|---|
| Зачем отдельная PostgreSQL | Приложение зависит от внешнего процесса; его версия и lifecycle не должны быть скрытым состоянием машины разработчика |
| Версия | Закреплённая patch-версия `postgres:18.6`; digest образа не фиксируется |
| Где конфигурация | Имена переменных — в отслеживаемом `.env.example`; локальные значения — в игнорируемом `.env` |
| Где данные | В project-scoped named volume `postgres-data` |
| Host port | `127.0.0.1:5433`; внутри контейнера PostgreSQL слушает `5432` |
| Обычная остановка | `docker compose down` удаляет контейнер и сеть, но сохраняет данные |
| Полный локальный reset | `docker compose down --volumes` удаляет данные только этого Compose-проекта |
| Подключение Spring | `DB_*` → `application.properties` → Spring `DataSource` → PostgreSQL JDBC driver |
| Главный подводный камень | `POSTGRES_*` инициализируют пустое хранилище, но не изменяют уже сохранённую базу |

## Большая схема: два пути одной конфигурации

`.env` не является глобальным источником настроек и сам ничего не «передаёт». Его независимо читают разные механизмы. Docker Compose использует файл для подстановки значений в `compose.yaml`, а Maven и Java увидят эти значения только после явной загрузки в shell environment.

```text
                                  .env
                 DB_NAME / DB_USER / DB_PASSWORD
                        DB_HOST / DB_PORT
                                   │
              ┌────────────────────┴────────────────────┐
              │                                         │
              │ Docker Compose читает .env              │ shell явно загружает/export
              │ для подстановки в compose.yaml          │ значения из .env
              ▼                                         ▼
         compose.yaml                              Maven Wrapper
              │                                         │
              │ DB_* → POSTGRES_*                       ▼
              ▼                                    Java process
 environment контейнера PostgreSQL                      │
              │                                         │ DB_*
              ▼                                         ▼
 официальный entrypoint образа                 application.properties
              │                              spring.datasource.*
              │ только если хранилище пустое             │
              ▼                                         ▼
        initdb / создание                       Spring DataSource
      пользователя и базы                               │
              │                                         │ JDBC
              ▼                                         ▼
   named volume postgres-data            localhost:5433 ─────────────┐
              │                                                     │
              ▼                                                     │
       PostgreSQL data directory                                   │
              │                                                     │
              ▼                                                     │
      PostgreSQL в контейнере ◀──── container port 5432 ◀──────────┘
```

Из этой схемы следуют три важных факта:

1. Compose не экспортирует переменные обратно в shell и не передаёт их автоматически Java-процессу.
2. `POSTGRES_DB`, `POSTGRES_USER` и `POSTGRES_PASSWORD` нужны entrypoint контейнера; Spring использует исходные `DB_*` через собственную конфигурацию.
3. Пароль существует в двух местах: желаемое значение в environment и фактическое состояние пользователя внутри PostgreSQL data directory.

## Главная мысль: environment не переписывает существующую БД

**Переменная окружения контейнера — это инструкция для первоначальной настройки, а не команда «обновить пароль в существующей БД».**

Официальный entrypoint образа применяет `POSTGRES_*`, когда PostgreSQL data directory отсутствует или пуст. После `initdb` пользователь, база и пароль становятся сохранённым состоянием в volume. При следующем старте entrypoint обнаруживает готовую data directory и не создаёт их повторно.

```text
ПЕРВЫЙ ЗАПУСК

.env: password=A
        │
        ▼
новый контейнер с POSTGRES_PASSWORD=A
        │
        ▼
volume отсутствует или пуст
        │
        ▼
entrypoint выполняет initdb
        │
        ▼
в PostgreSQL сохраняется пароль A
        │
        ▼
Spring использует A → соединение успешно


ОБЫЧНЫЙ RESTART ПОСЛЕ ИЗМЕНЕНИЯ .env

docker compose down
        │
        ├── контейнер удалён
        └── volume сохранён → в PostgreSQL всё ещё пароль A

.env: password=B
        │
        ▼
docker compose up создаёт новый контейнер
с POSTGRES_PASSWORD=B
        │
        ▼
entrypoint видит существующие данные
и пропускает первоначальную инициализацию
        │
        ▼
в PostgreSQL остаётся пароль A
        │
        ▼
Spring использует B → password authentication failed


СБРОС

docker compose down --volumes
        │
        ▼
project volume удалён
        │
        ▼
docker compose up
        │
        ▼
создан новый пустой volume
        │
        ▼
entrypoint применяет POSTGRES_PASSWORD=B
        │
        ▼
Spring использует B → соединение успешно
```

В учебном окружении без ценных данных reset — допустимый способ согласовать новую локальную конфигурацию с чистой БД. Если данные нужно сохранить, пароль меняют SQL-командой внутри PostgreSQL, а не удалением volume. Это уже другая операция и другой риск.

## Роли файлов и процессов

| Элемент | Роль | Чего не делает |
|---|---|---|
| `.env.example` | Документирует обязательные `DB_*`; безопасно хранится в Git | Не содержит рабочий пароль |
| `.env` | Хранит синтетические локальные значения разработчика | Не загружается автоматически во все процессы и не хранится в Git |
| `compose.yaml` | Описывает образ, mapping переменных, порт, volume и healthcheck | Не настраивает Spring-процесс, запущенный отдельно |
| `POSTGRES_*` | Управляют первоначальной инициализацией официального образа | Не обновляют пользователей существующей data directory |
| `application.properties` | Преобразует `DB_*` в `spring.datasource.*` | Не запускает PostgreSQL и не читает `.env` самостоятельно |
| `spring-boot-starter-jdbc` | Добавляет JDBC abstractions, `DataSource` auto-configuration и transaction infrastructure | Не содержит PostgreSQL JDBC driver |
| `org.postgresql:postgresql` | Реализует PostgreSQL JDBC protocol в runtime | Не создаёт базу и не управляет контейнером |
| named volume | Сохраняет PostgreSQL data directory между контейнерами | Не является backup и не меняется вместе с `.env` |

Существенная конфигурация Spring:

```properties
spring.datasource.url=jdbc:postgresql://${DB_HOST}:${DB_PORT}/${DB_NAME}
spring.datasource.username=${DB_USER}
spring.datasource.password=${DB_PASSWORD}
```

Существенное отображение Compose:

```yaml
services:
  postgres:
    image: postgres:18.6
    environment:
      POSTGRES_DB: ${DB_NAME:?DB_NAME must be set}
      POSTGRES_USER: ${DB_USER:?DB_USER must be set}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD must be set}
    ports:
      - "127.0.0.1:${DB_PORT:?DB_PORT must be set}:5432"
    volumes:
      - postgres-data:/var/lib/postgresql
```

`127.0.0.1` ограничивает опубликованный порт локальной машиной. Host port `5433` выбран потому, что `5432` уже занят другим локальным PostgreSQL. Это не меняет container port: внутри контейнера сервер продолжает слушать `5432`.

## Жизненный цикл

Запустить PostgreSQL и дождаться `healthy`:

```shell
docker compose up -d --wait postgres
```

Остановить окружение, сохранив данные:

```shell
docker compose down
```

Удалить только данные текущего Compose-проекта и создать чистую БД:

```shell
docker compose down --volumes
docker compose up -d --wait postgres
```

`down --volumes` — разрушительная операция для локальных данных этого проекта. Перед её выполнением нужно осознанно подтвердить, что данные не нужны.

Глобальные команды наподобие `docker volume prune` и `docker system prune` для этой задачи не подходят: их область действия шире проекта, поэтому они могут затронуть чужие локальные ресурсы.

## Запуск Spring с теми же значениями

Для отдельного Maven/Java-процесса переменные нужно явно экспортировать. Для shell-совместимого локального `.env` в `zsh`/`bash`:

```shell
set -a
source .env
set +a
./mvnw spring-boot:run
```

`source` исполняет файл как shell-код, поэтому допустим только для собственного доверенного `.env`. Не следует выполнять таким способом полученный извне файл.

## Что означает healthcheck

`pg_isready` отвечает на узкий вопрос: готов ли процесс PostgreSQL принимать подключения. Статус `healthy` не доказывает, что Spring использует правильный пароль, выбрал существующую базу или вообще открыл JDBC connection.

В задаче отдельно проверялось реальное соединение через Spring `DataSource#getConnection()`. Временный smoke test не был оставлен в коммите: повторяемая инфраструктура интеграционных тестов относится к issue #3.

Baseline `contextLoads()` также намеренно исключает DataSource auto-configuration. Поэтому обычная unit/build-проверка не зависит от заранее запущенной ручной БД.

## Диагностика по последнему успешному этапу

```text
TCP connection
      ↓
ответ процесса PostgreSQL
      ↓
authentication
      ↓
выбор database
      ↓
готовое JDBC connection
```

| Симптом | Что уже известно | Вероятная причина |
|---|---|---|
| `Connection refused` | До PostgreSQL не дошли | Контейнер остановлен, неверный host/port или port mapping |
| Timeout | Ответ вовремя не получен | Неверный адрес, сеть или зависший/неготовый процесс |
| `password authentication failed` | TCP и ответ PostgreSQL работают | Пароль Spring не совпадает с сохранённым паролем пользователя |
| `database ... does not exist` | Сервер ответил и дошёл до выбора БД | Неверный `DB_NAME` или база не была создана |
| Compose сообщает `healthy`, а Spring не подключается | Сервер готов принимать попытки | Нужно отдельно проверить credentials, database name и JDBC URL |

Сообщение об ошибке — не просто «всё сломано». Оно показывает, до какого слоя дошла попытка соединения.

## Что было доказано

В acceptance evidence зафиксировано:

- Compose разрешает модель с одним PostgreSQL `18.6` и project-scoped volume;
- контейнер достигает состояния `healthy`;
- прямой `SELECT 1` возвращает `1`;
- Spring открывает реальное JDBC-соединение и видит продукт `PostgreSQL`;
- неверный пароль даёт authentication failure;
- неверное имя БД даёт database-does-not-exist failure;
- остановленная зависимость даёт connection refused;
- PostgreSQL `system_identifier` сохраняется после обычного stop/start;
- после `down --volumes` и нового старта `system_identifier` меняется, то есть создаётся новая data directory;
- reset удаляет только `banking-api_postgres-data`, не затрагивая другие Docker-ресурсы;
- `./mvnw clean verify` завершается с `BUILD SUCCESS` на Java 25.0.2;
- в Git нет локального `.env` или literal credentials.

## Что намеренно отложено

В этот урок не входят:

- schema design и SQL migrations;
- постоянные accounts, balances и transactions;
- Testcontainers или другая инфраструктура повторяемых integration tests;
- JPA/Hibernate;
- production secret management;
- backup/restore и disaster recovery;
- replication, clustering и high availability;
- production deployment и observability.

Actuator также не был добавлен: application health и metrics не требовались для решения текущей проблемы. Зависимость должна отвечать на конкретное требование, а не появляться «на будущее».

## Самопроверка

Тема восстановлена в памяти, если можно своими словами ответить:

1. Почему Compose и Spring требуют двух независимых путей передачи одних `DB_*`?
2. Почему смена `POSTGRES_PASSWORD` не меняет пароль в существующем volume?
3. Чем отличаются контейнер, image и volume?
4. Что именно удаляет `docker compose down`, а что добавляет `--volumes`?
5. Почему `password authentication failed` подтверждает больше, чем `Connection refused`?
6. Что доказывает `pg_isready` и чего он не доказывает?
7. Почему project-scoped reset безопаснее глобального prune?
8. Почему рабочий `contextLoads()` не доказывает соединение с PostgreSQL?

Transfer-проверка: если контейнер Redis использует environment только при создании конфигурации или данных, что произойдёт после изменения `.env` при сохранённом volume и как это проверить без удаления чужих ресурсов?

Навигация: [[M0.1 — Spring Boot baseline|M0-1-Initialize-Spring-Boot-Project]] · [[Дорожная карта M0–M11|Roadmap]] · [[Главная|Home]]
