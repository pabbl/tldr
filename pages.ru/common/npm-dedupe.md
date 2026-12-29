# npm dedupe

> Уменьшать дублирование в каталоге `node_modules`.
> Больше информации: <https://docs.npmjs.com/cli/npm-dedupe/>.

- Дедуплицировать пакеты в `node_modules`:

`npm {{[ddp|dedupe]}}`

- Пропустить опциональные/peer зависимости при дедупликации:

`npm {{[ddp|dedupe]}} --omit {{optional|peer}}`

- Включить подробное логирование для отладки:

`npm {{[ddp|dedupe]}} --loglevel verbose`
