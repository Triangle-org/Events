# Contributing / Внесение изменений

## English

Triangle Events is a Composer library for application event listeners. Preserve the public API and the declared PHP, Triangle Engine, and Server compatibility. Read the [detailed contribution guide](.github/CONTRIBUTING.md) and [Code of Conduct](.github/CODE_OF_CONDUCT.md) before opening a pull request.

Run the checks declared by the package and CI:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run test
```

The test script checks Engine compatibility. CI also validates PHP syntax. Add regression coverage when behavior changes; do not include credentials, real event payloads, or production logs. Update the bilingual README if a public contract changes.

## Русский

Triangle Events — Composer-библиотека слушателей событий приложения. Сохраняйте публичный API и объявленную совместимость PHP, Triangle Engine и Server. Перед pull request прочитайте [подробные правила участия](.github/CONTRIBUTING.md) и [Кодекс поведения](.github/CODE_OF_CONDUCT.md).

Выполните проверки из манифеста и CI:

```sh
composer validate --strict
composer audit --locked --no-interaction
composer run test
```

Тестовый скрипт проверяет совместимость с Engine; CI также проверяет синтаксис PHP. При изменении поведения добавляйте регрессионную проверку. Не включайте credentials, реальные события или production-логи. При изменении публичного контракта обновите README на обоих языках.
