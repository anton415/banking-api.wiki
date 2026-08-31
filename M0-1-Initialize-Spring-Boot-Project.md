# Урок M0.1 — Воспроизводимый Spring Boot baseline

> Быстрая заметка о минимальном воспроизводимом Spring Boot baseline: какие версии и настройки выбраны, как устроен запуск и что именно доказывает smoke test.

Основа заметки: [Issue #1 — Initialize repository and Spring Boot project](https://github.com/anton415/banking-api/issues/1), [baseline proposal](https://github.com/anton415/banking-api/issues/1#issuecomment-5463779822), [acceptance evidence](https://github.com/anton415/banking-api/issues/1#issuecomment-5463956252) и коммит [`e52029b` — Initialize Spring Boot project](https://github.com/anton415/banking-api/commit/e52029bd099e79137a0e65c49b291bc9767fa5bf).

## За одну минуту

| Вопрос | Ответ |
|---|---|
| JDK | Java 25; конкретные vendor и patch-version проект не фиксирует |
| Framework | Spring Boot 4.1.1 |
| Build tool | Maven 3.9.16 через Maven Wrapper 3.3.4 |
| Runtime dependency | `spring-boot-starter` |
| Test dependency | `spring-boot-starter-test` со scope `test` |
| Тип приложения сейчас | Non-web: HTTP server и REST API ещё отсутствуют |
| Минимальная проверка | `contextLoads()` поднимает Spring test context |
| Главная гарантия шага | Fresh checkout можно собрать, протестировать и запустить без скрытого состояния IDE |

Ментальная модель двух основных путей:

```text
установленный JDK 25
        ↓
Maven Wrapper → Maven 3.9.16 → настройки pom.xml
        ↓
        ├── test / clean verify
        │       ↓
        │   @SpringBootTest создаёт Spring test context
        │
        └── spring-boot:run
                ↓
            BankingApiApplication.main(...)
                ↓
            SpringApplication.run(...) создаёт ApplicationContext
```

Wrapper фиксирует Maven, но не устанавливает JDK. Значение `<java.version>25</java.version>` задаёт Java release для сборки, но не делает среду герметичной и не фиксирует vendor или patch-version JDK.

## Что добавлено

| Файл | Роль |
|---|---|
| `pom.xml` | Координаты проекта, Java 25, Spring Boot 4.1.1, зависимости и build plugin |
| `mvnw`, `mvnw.cmd` | Одинаковая точка входа в Maven на Unix/macOS и Windows |
| `.mvn/wrapper/maven-wrapper.properties` | Зафиксированный Maven distribution |
| `BankingApiApplication.java` | Bootstrap-класс Spring Boot |
| `application.properties` | Имя приложения |
| `BankingApiApplicationTests.java` | Минимальный context smoke test |
| `.gitignore` | Исключение build output, IDE-файлов, локальных настроек и типичных секретных файлов |
| `.gitattributes` | Предсказуемые окончания строк для wrapper-скриптов |

## Ключевая конфигурация

### `pom.xml`

Существенная часть конфигурации из коммита:

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>4.1.1</version>
    <relativePath/>
</parent>

<groupId>io.github.anton415</groupId>
<artifactId>banking-api</artifactId>
<version>0.0.1-SNAPSHOT</version>

<properties>
    <java.version>25</java.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>

    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-maven-plugin</artifactId>
        </plugin>
    </plugins>
</build>
```

Не путать три роли:

| Элемент | Что делает |
|---|---|
| `spring-boot-starter-parent` | Управляет версиями поддерживаемого Spring Boot набора зависимостей и стандартными build-настройками |
| `spring-boot-starter` | Добавляет минимальный Spring Boot runtime, auto-configuration и logging |
| `spring-boot-maven-plugin` | Даёт команды Spring Boot для запуска и упаковки приложения |

`spring-boot-starter-test` нужен только при тестировании, поэтому `scope=test` не добавляет test-библиотеки в runtime classpath приложения.

`0.0.1-SNAPSHOT` означает развивающуюся, ещё не финальную версию артефакта.

### Maven Wrapper

```properties
wrapperVersion=3.3.4
distributionType=only-script
distributionUrl=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/3.9.16/apache-maven-3.9.16-bin.zip
```

- `wrapperVersion` — версия wrapper-скриптов.
- `distributionUrl` — точная Maven distribution, которую запустит wrapper.
- `only-script` позволяет не хранить `maven-wrapper.jar` в репозитории.
- Первый запуск требует сети для загрузки Maven и ещё не закэшированных зависимостей.

В конфигурации нет `distributionSha256Sum`. Поэтому этот baseline фиксирует URL и версию Maven, но не заявляет герметичную, byte-for-byte или supply-chain-verified сборку.

### Bootstrap-класс

```java
package io.github.anton415.bankingapi;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class BankingApiApplication {

    public static void main(String[] args) {
        SpringApplication.run(BankingApiApplication.class, args);
    }
}
```

`@SpringBootApplication` объединяет:

- Java configuration;
- auto-configuration;
- component scanning.

Bootstrap-класс находится в корневом package `io.github.anton415.bankingapi`, поэтому будущие компоненты в его подпакетах попадут в стандартный component scan.

### Настройка приложения

```properties
spring.application.name=banking-api
```

Эта настройка задаёт логическое имя приложения. Она не создаёт HTTP endpoint, database connection или бизнес-функцию.

### Context smoke test

```java
package io.github.anton415.bankingapi;

import org.junit.jupiter.api.Test;
import org.springframework.boot.test.context.SpringBootTest;

@SpringBootTest
class BankingApiApplicationTests {

    @Test
    void contextLoads() {
    }
}
```

Пустое тело здесь намеренно: `@SpringBootTest` пытается создать Spring test context, а тест проходит, если context загружается без исключения.

Тест подтверждает:

- тестовый класс обнаруживается и запускается;
- базовая Spring Boot конфигурация совместима в проверенной среде;
- Spring test context может быть создан.

Тест не подтверждает:

- HTTP-поведение;
- database connectivity;
- банковские правила и денежные инварианты;
- вызов production `main`;
- корректность packaged JAR;
- production-конфигурацию или production startup.

### Repository hygiene

Окончания строк wrapper-скриптов:

```gitattributes
/mvnw text eol=lf
*.cmd text eol=crlf
```

Существенный фрагмент `.gitignore`:

```gitignore
target/

.env
.env.*
!.env.example
*.key
*.pem
*.p12
*.pfx
*.jks
application-local.properties
application-local.yml
application-local.yaml

.idea
.vscode/
```

`.gitignore` снижает риск случайно добавить локальный или секретный файл, но не является защитой секрета: уже отслеживаемый файл остаётся в Git и его истории. В репозитории используются только синтетические данные и никогда не хранятся реальные банковские данные или credentials.

## Команды, которые нужно помнить

### Unix/macOS

```bash
java -version
./mvnw --version
./mvnw clean verify
./mvnw test
./mvnw spring-boot:run
```

### Windows

```powershell
java -version
mvnw.cmd --version
mvnw.cmd clean verify
mvnw.cmd test
mvnw.cmd spring-boot:run
```

`clean verify` уже запускает тесты. Отдельный `test` удобен для короткого цикла обратной связи.

В acceptance evidence для коммита `e52029b` зафиксировано:

- Maven 3.9.16 и Java 25.0.2;
- compilation с `release 25`;
- 1 test, 0 failures, 0 errors, 0 skipped;
- создан `target/banking-api-0.0.1-SNAPSHOT.jar`;
- результат `BUILD SUCCESS`;
- при запуске появился лог `Started BankingApiApplication`.

Приложение после старта завершается нормально: `spring-boot-starter-web` не добавлен, поэтому долгоживущего HTTP server пока нет.

## Быстрая диагностика

| Наблюдение | Что проверить |
|---|---|
| `./mvnw --version` показывает Java ниже 25 | `JAVA_HOME` и `PATH`: wrapper не устанавливает JDK |
| Сборка сообщает `invalid target release: 25` | Maven запущен не под JDK 25 |
| Приложение пишет `Started ...` и сразу завершается | Для текущего non-web baseline это ожидаемо |
| Нет HTTP endpoint | В проекте намеренно отсутствует `spring-boot-starter-web` |
| Первый запуск что-то загружает | Wrapper получает Maven distribution, Maven — зависимости |
| `contextLoads` проходит | Это smoke test конфигурации, а не доказательство бизнес-корректности |
| Игнорируемый файл всё ещё виден в Git | `.gitignore` не действует задним числом на tracked-файлы |

## Что намеренно отложено

В этот урок не входят:

- Spring Web MVC, controllers и REST contract;
- PostgreSQL, JPA и migrations;
- accounts, balances, transfers, amount и currency;
- validation и business tests;
- transaction boundaries, concurrency и partial failures;
- duplicate handling и idempotency;
- authentication, authorization и auditability;
- production observability, deployment и compliance claims.

Это не дефекты baseline. Эти механизмы должны появляться после конкретного требования или обнаруженного failure mode, а не «на будущее».

## Самопроверка

Тема восстановлена в памяти, если можно своими словами ответить:

1. Почему Maven Wrapper фиксирует Maven, но не делает JDK воспроизводимым?
2. Чем отличаются Spring Boot parent, starter и Maven plugin?
3. Что именно доказывает `contextLoads` и чего он не доказывает?
4. Почему приложение сейчас завершается после успешного старта?
5. Почему `spring-boot-starter-test` имеет `scope=test`?
6. Почему Web и PostgreSQL не были добавлены в первый коммит?
7. Какой отдельной командой и проверкой можно доказать запуск именно packaged JAR?

При изменении Java, Spring Boot или Maven нужно обновить соответствующий источник версии, выполнить проверку на fresh checkout и записать фактические результаты в связанную issue.

Навигация: [[Дорожная карта M0–M11|Roadmap]] · [[Главная|Home]]
