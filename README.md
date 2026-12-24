# qa-mcp для 1С · Linux x86-64

**[Выпуск v0.5.1](https://github.com/vlikhobabin/qa-mcp-dist/releases/tag/v0.5.1)** · [Архив](https://github.com/vlikhobabin/qa-mcp-dist/releases/download/v0.5.1/qa-mcp-v0.5.1-linux-amd64.tar.gz) · [SHA-256](https://github.com/vlikhobabin/qa-mcp-dist/releases/download/v0.5.1/qa-mcp-v0.5.1-linux-amd64.tar.gz.sha256)

qa-mcp запускает свой локальный TestClient и управляет интерфейсом 1С по
протоколу тестирования. Агент обращается к серверу на Go через MCP stdio.
Отдельный экземпляр 1С «Менеджер тестирования» не требуется. Для действий
в 1С нужны платформа, клиентская лицензия и допуск к тестовой базе.
Проверить каталог и разобрать Gherkin можно без запуска 1С.

**В v0.5.1** сценарии Excel проверяют промежуточную диагностику и строки
после отмены вопроса без итогового сообщения. Настройки v0.5.0 совместимы.
После замены комплекта переподключите MCP. При переходе с более ранних
версий обновите также настройки запуска и инструкции агента.

В проектах 1С используйте профиль `standalone` с 41 инструментом.
В [12 группах](#каталог-действий) передавайте действие в `action`,
а параметры в `args`. Используйте выделенную тестовую базу.
Действия через интерфейс могут менять данные.

- [Установка и полная замена](#установка-и-полная-замена)
- [Настройка агента](#профили-и-запуск) · [Файловая и серверная базы](#клиент-1с)
- [Первая проверка](#проверка-агента) · [Пример Excel](#пример-excel-для-адаптации)

Для Linux используйте прямые ссылки выше. Метка Latest сохранена за
[выпуском v0.2.2 для Windows](https://github.com/vlikhobabin/qa-mcp-dist/releases/tag/v0.2.2).

## Загрузка v0.5.1

Выполните в Bash в новом каталоге. При ошибке загрузки или несовпадении
суммы остановитесь до распаковки.

```bash
(
  set -euo pipefail
  name=qa-mcp-v0.5.1-linux-amd64.tar.gz
  url=https://github.com/vlikhobabin/qa-mcp-dist/releases/download/v0.5.1
  curl -fsSLO "$url/$name"
  curl -fsSLO "$url/$name.sha256"
  sha=9ebcd2e97b29254fc834ef9f1ac95d92fc28d6e2e1f61a6102af07f51a8d1200
  printf '%s  %s\n' "$sha" "$name" | cmp - "$name.sha256"
  sha256sum --check "$name.sha256"
)
```

## Установка и полная замена

Получите архив и файл суммы из доверенного канала поставки. Сравните сумму
с согласованной для этого выпуска. Завершите свои TestClient и старые
сессии MCP. Пример для выделенного каталога пользователя в Bash

```bash
set -euo pipefail
umask 077
kit=qa-mcp-v0.5.1-linux-amd64
sha256sum --check "$kit.tar.gz.sha256"
stage=$(mktemp -d)
tar --no-same-owner -xzf "$kit.tar.gz" -C "$stage"
(cd "$stage/$kit" && sha256sum --check SHA256SUMS)
dest="$HOME/.local/opt/qa-mcp"
install -d -m 700 "$dest" "$HOME/.local/bin"
install -m 700 "$stage/$kit/qa-mcp" "$dest/qa-mcp.new"
install -m 600 "$stage/$kit"/{README.md,VERSION,SHA256SUMS,LICENSE,NOTICE,GO-LICENSE} "$dest/"
mv -fT "$dest/qa-mcp.new" "$dest/qa-mcp"
ln -sfnT "$dest/qa-mcp" "$HOME/.local/bin/qa-mcp"
(cd "$dest" && sha256sum --check SHA256SUMS)
rm -r -- "$stage"
```

В общем runtime замените бинарник централизованно и укажите один путь
во всех обёртках. Синхронно замените обёртки, инструкции и примеры агента.
Удалите прежние параметры проектного режима, планы разрешений и флаги
снимков из окружения и файла цели. Они приводят к отказу при старте.
Сохраните приватные данные и отчёты. После сверки новой установки удалите
устаревший комплект. Откройте свежую сессию агента и заново получите каталог.

## Профили и запуск

| Где | QA_MCP_TOOL_PROFILE | Инструменты |
|---|---|---|
| Все проекты 1С | `standalone` | 41, в том числе 12 групп с 37 действиями |
| Только репозиторий разработчика qa-mcp | `research` | Те же 41 плюс `echo_jsonrpc_arguments`, `generate_smoke_suite`, `autofill_required_fields`, `measure_scenario` |

Профиль задаёт процесс запуска. При отсутствии переменной выбран
`standalone`. Пустое и неизвестное значения запрещены. Не передавайте
профиль внутри файла базы. Обёртка проекта должна явно задавать
`standalone` даже при унаследованном значении `research`.

Пример конфигурации агента для проекта 1С. Замените пути на абсолютные
пути пользователя агента. Для каждого проекта выделите свой свободный
локальный TPort и свой `QA_MCP_HOME`.

```json
{
  "mcpServers": {
    "qa-mcp": {
      "command": "/home/agent/.local/bin/qa-mcp",
      "env": {
        "QA_MCP_TRANSPORT": "stdio",
        "QA_MCP_TOOL_PROFILE": "standalone",
        "QA_MCP_HOME": "/srv/qa/training",
        "QA_MCP_TARGET_ENV_FILE": "/srv/qa/training/client.env",
        "QA_MCP_CLIENT_PORT": "15541"
      }
    }
  }
}
```

В Codex используйте тот же абсолютный путь и переменные

```toml
[mcp_servers."qa-mcp"]
command = "/home/agent/.local/bin/qa-mcp"
startup_timeout_sec = 45
tool_timeout_sec = 240

[mcp_servers."qa-mcp".env]
QA_MCP_TRANSPORT = "stdio"
QA_MCP_TOOL_PROFILE = "standalone"
QA_MCP_HOME = "/srv/qa/training"
QA_MCP_TARGET_ENV_FILE = "/srv/qa/training/client.env"
QA_MCP_CLIENT_PORT = "15541"
```

Для разработки qa-mcp выберите `research` в локальной обёртке этого
репозитория, свой порт, отдельную учебную File и свой каталог результатов.
Профиль меняет доступность служебных вызовов. Привязка базы фиксирует цель
для процесса и сохраняет состав и схемы инструментов.

## Клиент 1С

Создайте каталоги `QA_MCP_HOME`, `inbox` и `results` внутри него с правами
0700 пользователя агента. Файл цели должен принадлежать этому пользователю,
иметь права 0600 и прямой абсолютный путь без символических ссылок.
Укажите ровно одну цель. Храните файл, книги, снимки и отчёты вне Git.

Пример для одноразовой файловой копии

```dotenv
INFOBASE_PATH=/srv/qa/test-base
PLATFORM_ROOT=/opt/1cv8/x86_64/8.3.27.2130
TEST_CLIENT_KIND=thin
```

### Серверная ИБ Linux

```dotenv
CONNECTION_STRING='Srvr="localhost";Ref="Training";'
PLATFORM_ROOT=/opt/1cv8/x86_64/8.3.27.2214
TEST_CLIENT_KIND=thin
```

Для серверной ИБ используйте тонкий клиент. При необходимости добавьте
`TEST_CLIENT_USER` и `TEST_CLIENT_PASSWORD` только в закрытый файл.
Уберите параметры базы, платформы и входа из окружения привязанного процесса.
Не передавайте их агенту или в запросе запуска. Для серверной базы 1С получает
аргументы через файловый дескриптор. Для File параметры входа могут быть видны
в аргументах процесса. Защитите доступ к учётной записи Linux.

Для языка интерфейса задайте в файле `TEST_CLIENT_LANGUAGE=ru` или `en`,
для регионального формата — `TEST_CLIENT_LOCALE=ru_RU` или `en_US`.
При пропуске параметра действует выбор платформы. Сверяйте точный текст
диалогов, представление дат и чисел на целевой базе.

Без фиксированной цели уберите `QA_MCP_TARGET_ENV_FILE`. Тогда в
`launch_test_client` можно передать путь `env_file` и локальный `port`.
В проекте 1С оставьте цель закреплённой. Отдельный Менеджер тестирования,
Python, внешнее подключение к клиенту и сетевой транспорт MCP не нужны.

## Проверка агента

Выполните `initialize` и `tools/list`. Ожидается версия `v0.5.1`.
Ниже приведены параметры `tools/call`, по одному объекту на строку.
Вызовы первого блока не запускают 1С.

```jsonl
{"name":"infobase_info","arguments":{}}
{"name":"search_for_steps","arguments":{"keywords":"окно"}}
{"name":"transpile","arguments":{"feature_text":"Сценарий: Проверка окна\n  Дано я читаю активное окно\n"}}
```

Сверьте адрес тестовой базы и шаг `read_active_window`. Успешная компиляция
не подтверждает работу формы. Следующие действия выполняйте по одному
только после допуска и проверки доступности платформы, базы и порта.
Замените `RUN` и число 12345 значениями `lifecycle_id` и `pid` из ответа
на запуск. Не переносите идентификаторы между сессиями.

```jsonl
{"name":"launch_test_client","arguments":{"wait_sec":60,"settle_sec":5}}
{"name":"test_client_status","arguments":{"action":"status","args":{"lifecycle_id":"RUN","pid":12345}}}
{"name":"test_client_status","arguments":{"action":"diagnose","args":{"lifecycle_id":"RUN"}}}
{"name":"get_window_list_testclient","arguments":{"lifecycle_id":"RUN"}}
{"name":"run_step","arguments":{"lifecycle_id":"RUN","kind":"read_active_window"}}
{"name":"get_test_results","arguments":{}}
{"name":"write_test_report","arguments":{"out_dir":"check-001"}}
{"name":"stop_test_client","arguments":{"pid":12345,"lifecycle_id":"RUN"}}
```

Проверьте владельца процесса и порта. При `diagnose` возможны
`result.status=partial` и `outcome=failed` при доступном порте. Вход
подтверждайте чтением ожидаемой формы. При ошибке запуска с идентификатором
очистки также завершите свой клиент. В блоке завершения всегда вызывайте
`stop_test_client`, проверяйте `stopped`, `client_stopped`, `xvfb_stopped`
для собственного Xvfb и освобождение порта. Журнал доступен до конца сессии MCP.

## Каталог действий

У каждой группы обязательны `action` и `args`. В `args` всегда передавайте
`lifecycle_id` своего клиента. Выберите ветвь `inputSchema.oneOf` по
`properties.action.const`. Поля разных действий нельзя смешивать.
Читайте `isError`, `structuredContent.outcome` и `structuredContent.result`.

| Группа | Допустимые action |
|---|---|
| `test_client_status` | `status`, `diagnose` |
| `activate_window` | `open_list`, `open_card`, `close`, `activate` |
| `assert_form_value` | `check`, `wait` |
| `form_control` | `control`, `page`, `button`, `list`, `menu`, `choice`, `toggle` |
| `write_form_value` | `text`, `sequence`, `date`, `reference`, `labels_x11`, `text_xtest` |
| `read_list_grid` | `row`, `cell`, `grid` |
| `search_list` | `standard`, `advanced` |
| `navigate_table` | `navigate`, `row`, `all` |
| `add_table_row` | `new`, `copy` |
| `set_table_cell` | `value`, `calendar_x11` |
| `spreadsheet_area` | `cell`, `area` |
| `run_scenario` | `scenario`, `draft` |

- `confirmed` подтверждает результат. Сверьте содержимое `result` с задачей.
- `failed` означает установленное расхождение, ошибку или неполную проверку.
  Смотрите `result.error`, `status` и результаты конкретных шагов.
- `rejected` означает отказ до действия. Проверьте схему, цель и поколение.
- `unknown` означает, что действие могло состояться. Сохраните диагностику,
  завершите свой клиент и проверьте исходное состояние. Автоматический повтор
  запрещён. При `unresolved-command` не посылайте новую команду формы.
  Сначала проверьте, ожидается ли ответ на явно полученный вопрос.
- В последовательностях `last_confirmed_step` указывает последний
  подтверждённый шаг с единицы. При отсутствии подтверждения поле может
  отсутствовать. Проверяйте и итог, и шаги.

Остальные 29 инструментов принимают аргументы напрямую.

| Задача | Имена |
|---|---|
| Привязка и клиент | `infobase_info`, `get_state`, `launch_test_client`, `stop_test_client` |
| Окна и снимки | `get_window_list_testclient`, `get_window_list`, `capture_screenshot` |
| Интерфейс | `read_form_descriptor`, `inspect_test_objects`, `command_interface`, `field_editor`, `document_field`, `send_keys` |
| Данные и таблицы | `read_record`, `read_table_cell`, `set_list_view`, `move_table_row`, `delete_table_row` |
| Отчёт, сообщения и диалоги | `run_report`, `read_user_messages`, `file_dialog`, `answer_dialog` |
| Сценарии и результаты | `search_for_steps`, `transpile`, `run_step`, `get_test_results`, `write_test_report` |
| Наблюдение | `ui_log_recording`, `client_performance` |

## Пример работы со списком

Замените имена метаданных, таблицы и колонок значениями своей конфигурации.
Получайте актуальные ID из текущего клиента. `window_id` внутреннего окна
1С и ID окна ОС принадлежат разным наборам.

```jsonl
{"name":"activate_window","arguments":{"action":"open_list","args":{"lifecycle_id":"RUN","catalog":"Справочник.Товары"}}}
{"name":"inspect_test_objects","arguments":{"lifecycle_id":"RUN","operation":"find_all","kind":"ManagedForm"}}
{"name":"read_list_grid","arguments":{"action":"grid","args":{"lifecycle_id":"RUN","open_link":"e1cib/list/Справочник.Товары","table":"Список","columns":["Код","Наименование"],"key_column":"Код","max_rows":3,"refresh":false}}}
{"name":"capture_screenshot","arguments":{"lifecycle_id":"RUN","out_path":"list.png"}}
```

Обход меняет текущую строку. `end_of_list` подтверждает конец,
`max_rows` означает достижение лимита. Не используйте переход за границу
как способ найти конец списка. Выбирайте строки по уникальному ключу.
Пометка удаления меняет данные ИБ даже без отдельного сохранения.

## Сценарии, документы и файлы

Следующий запрос рассчитан на тестовую запись. Подставьте известный UUID
и ожидаемое значение поля. Сначала проверьте тот же текст через `transpile`.

```jsonl
{"name":"run_scenario","arguments":{"action":"scenario","args":{"lifecycle_id":"RUN","feature_text":"Сценарий: Карточка\n  Когда Я читаю запись 'Справочник.Товары' с идентификатором '11111111-2222-4333-8444-555555555555'\n  Тогда элемент формы с именем 'Код' стал равен '000000001'\n","screenshot_on_failure":true}}}
```

Для `scenario` выберите ровно один источник — `feature_text` или строку
`scenario_json` из компилятора. Для документа дополните `step_inputs` по
номерам шагов из `transpile`. Вариант `draft` служит для ввода в форму
без сохранения. Для проверки импорта действуйте по согласованному сценарию.
В вызовах `file_dialog`, `answer_dialog` и `read_table_cell` с черновиком
обязательны `lifecycle_id` и `form_id` прямо в `arguments`. У групп оба
идентификатора передавайте внутри `arguments.args` для действий на форме.

1. Получите `form_id` списка. Через `form_control` с действием `button`
   задайте `target_button` и `expected_form`. Убедитесь, что открылась новая
   форма. Используйте её собственный ID для `page` и дальнейших действий.
2. Для `file_dialog` с `operation=choose` положите проверенную книгу в
   `QA_MCP_HOME/inbox` с правами 0600. Передайте `form_id`, `target_button`,
   одно имя XLS/XLSX в `files`, SHA-256 содержимого в `sha256` нижнего
   регистра и массив возможных итоговых сообщений `result_messages`.
3. Сверьте вопрос, ответьте через `answer_dialog` по точным
   `dialog_text` и `target_button`. Проверьте очистку очереди, новые
   сообщения и независимо прочитайте строки и суммы через `read_table_cell`.
4. Завершите черновик через `activate_window` с `action=close`, `form_id`
   и точным `discard_question`, если он требуется. Убедитесь, что форма
   закрыта без записи. Возможные эффекты команд определяет конфигурация 1С.
5. Выгрузите JUnit и Allure в новый подкаталог `QA_MCP_HOME/results`.
   В `out_dir` задайте новое имя без пути. Сверьте число результатов,
   статусы и вложения. Перед `clear=true` сохраните нужные данные.

После новой итоговой сводки в `messages` доступны и промежуточные
сообщения загрузки. Укажите в `result_messages` только варианты сводки.
Сразу после выбора файла или последнего ответа можно подряд проверить
диагностику и итог шагами `Тогда Появилось сообщение '…'`. Каждый шаг ищет
точный текст среди новых сообщений текущей операции.

При ответе `Cancel` или `Отмена` на вопрос сводки может не быть. Проверьте
возврат к исходному черновику и сравните строки таблицы. Если результат
команды неизвестен, остановите свой клиент без повторного нажатия.

### Пример Excel для адаптации

Выполняйте только на разрешённой базе с известными данными. Согласуйте
кнопки и ответы на вопросы. Замените условные имена и значения.

```gherkin
# language: ru
Функционал: Загрузка в новый заказ

Сценарий: Проверка загруженных строк без записи
  Когда Я создаю новый документ 'Заказ'
  И Я перехожу к закладке с именем 'Товары'
  И В поле с именем 'Комментарий' я ввожу текст 'QA'
  И Я жду значения 'QA' в поле 'Комментарий'
  Тогда Элемент формы с именем 'Комментарий' стал равен 'QA'
  Когда Я выбираю файл Excel 'test.xlsx' кнопкой 'ЗагрузитьИзExcel'
  И На вопрос 'Очистить строки?' я отвечаю 'Да'
  Тогда Появилось сообщение 'Загружено 2 строки'
  И В таблице 'Товары' ровно '2' строк
  И Таблица 'Товары' равна:
    | Код | Цена  |
    | A   | 12,00 |
    | B   | 23,00 |
  И Я закрываю текущее окно
```

Сверьте подсказки `step_inputs` после `transpile`. Передайте в
`run_scenario` с действием `scenario` сам текст в `args.feature_text`,
свой `args.lifecycle_id` и следующие данные в `args.step_inputs`.
Вместо нулей подставьте SHA-256 книги. Для шага 11 опустите всю запись,
если вопрос сохранения отсутствует. При изменении текста сверьте номера заново.

```json
[
  {"step":1,"list_form":"Документ.Заказ.Форма.ФормаСписка","target_button":"ФормаСоздать","expected_form":"Документ.Заказ.Форма.ФормаДокумента"},
  {"step":3,"commit_partner":"Дата"},
  {"step":6,"sha256":"0000000000000000000000000000000000000000000000000000000000000000","result_messages":["Загружено 2 строки"]},
  {"step":9,"key_column":"Код","column":"Цена"},
  {"step":11,"discard_question":"Сохранить изменения?"}
]
```

## Разрешённая выгрузка EPF на копии File

Только для разрешённой одноразовой тонкой File с фиксированной целью.
Поместите проверенную обработку и JSON-описание в закрытый `inbox`.
В `launch_test_client` задайте `open_epf=true` и имя описания в `epf_fixture`.
Описание содержит абсолютный `path` обработки, `sha256`, `base_sha256`
файла 1Cv8.1CD, `output` равный абсолютному пути `QA_MCP_HOME/results/epf`,
имя результата `file`, поля `form`, `field`, `value`, `folder_field`,
`table`, `key_column`, `column`, `key`, `cell`, `flag`, логический `checked`,
а также `button`, `status`, `ready`, `running`, `done`, `row_error`.
В этой сессии используйте `run_scenario` с `action=scenario` и
`args.epf_action` вместо текста или JSON сценария. Последовательно
проверьте `prepare`, однократный `execute` и при необходимости `observe`.
Не подтверждайте предупреждения платформы автоматически.

### Зависимости Linux по операциям

Для запуска нужен установленный клиент 1С с доступной лицензией, доступ к
базе, Xvfb с XRes и `/usr/bin/matchbox-window-manager`. Для `thin` нужен
`1cv8c`, для `thick` нужен `1cv8` из выбранного `PLATFORM_ROOT`. Серверу
нужен доступ к сведениям о своих процессах и сокетах в `/proc`.

| Операция после запуска | Что требуется дополнительно |
|---|---|
| `get_window_list_testclient`, чтение записи, полей и модели по протоколу | Экранные утилиты и OCR не требуются |
| `get_window_list` для окон ОС | `xdotool` |
| `capture_screenshot` и снимок ошибки BDD | `xdotool`, `xwininfo`, ImageMagick `import` |
| `send_keys`, `write_form_value/text_xtest`, `write_form_value/labels_x11` | `xdotool` и `xwininfo`. Подписи полей читаются из модели 1С |
| Календарь `set_table_cell/calendar_x11` и выбор сообщения `choose_display` | XTEST, `xdotool`, `xwininfo`, ImageMagick `import` и `convert`, Tesseract с языками `rus` и `eng`. Календарю также нужен `xprop` |
| `file_dialog`, выгрузка `document_field` и `spreadsheet_area` | Общий с TestClient каталог `/tmp`. Go создаёт в нём закрытый подкаталог для операции и удаляет свои временные файлы |
| Замер `measure_scenario` | Тонкий клиент и `dbgs` той же установки |

В Linux на тонком клиенте проверены одноразовые File 8.3.27.2130 и тестовая
серверная копия 8.3.27.2214 с чтением, черновиком, Excel и отчётами.
На других версиях и конфигурациях проведите собственную проверку.
Для `ui_log_recording` заранее установите `QA_MCP_UI_LOG_BASE` на разрешённую
одноразовую File. Не объединяйте запись с запуском EPF. Замер BSL в
`research` требует тонкого клиента, локальной File и свободного TPort.
