[← CoachFlow](README.md) &nbsp; · &nbsp; [English](dependencies.en.md)

# Справочник зависимостей

В проекте 25 прямых зависимостей приложения и 10 для разработки. Для каждой привожу пример применения или указываю, что удалось подтвердить только наличие пакета.

[Кабинеты и данные](#кабинеты-и-данные) · [Импорт, медиа и обработка ответов](#импорт-медиа-и-обработка-ответов) · [Интерфейс](#интерфейс) · [Предпросмотр и ограниченное использование](#предпросмотр-и-ограниченное-использование) · [Инструменты разработки](#инструменты-разработки) · [500 транзитивных](#транзитивные-пакеты)

## Кабинеты и данные

| Пакет | Применение |
| --- | --- |
| `next` | Маршруты кабинетов и серверные операции. Например, создание занятия в календаре. |
| `react` | Состояние интерфейса. Тренер отмечает клиентов для выборочной правки. |
| `react-dom` | Портал для диалога выбора упражнения поверх конструктора. |
| `@supabase/ssr` | Сессия на сервере при загрузке кабинета с cookie. |
| `@supabase/supabase-js` | Вызов функции PostgreSQL при ответе клиента на приглашение. |
| `jose` | Проверка подписанного токена при входе пользователя. |
| `date-fns` | Вычисляет даты начала недели в календаре и сроки продукта. |
| `date-fns-tz` | Переводит начало локального дня тренера в границу периода выручки. |

## Импорт, медиа и обработка ответов

| Пакет | Применение |
| --- | --- |
| `xlsx` | Извлекает строки тренировочной программы из электронной таблицы. |
| `mammoth` | Читает текст документа DOCX для последующего разбора упражнений. |
| `unpdf` | Получает текст и расположение объектов PDF. Сканам может потребоваться OCR. |
| `sharp` | Подготавливает изображения и обложки для упражнений. |
| `jsonrepair` | Пытается восстановить структуру повреждённого ответа модели. Значения проверяются отдельно. |

## Интерфейс

| Пакет | Применение |
| --- | --- |
| `react-swipeable` | Обрабатывает свайпы в календаре и просмотрщике изображений. |
| `clsx` | Собирает классы с учётом состояния, например выбора элемента. |
| `tailwind-merge` | Разрешает конфликты классов при переопределении стиля компонента. |
| `lucide-react` | Значки действий конструктора тренировок. |
| `@phosphor-icons/react` | Пиктограммы навигации кабинетов тренера и клиента. |

## Предпросмотр и ограниченное использование

| Пакет | Применение |
| --- | --- |
| `@tabler/icons-react` | Найден в предпросмотре дизайна. Рабочее применение не подтверждено. |
| `framer-motion` | Анимация раскрывающихся вкладок в демонстрационной навигации. |
| `usehooks-ts` | Обрабатывает нажатие вне тех же вкладок. |
| `ffmpeg-static` | Подключён в модуле сжатия видео. Вызов из клиентской загрузки не подтверждён. |
| `class-variance-authority` | Предназначен для вариантов оформления. Прямой импорт в исходниках приложения не найден. |
| `dompurify` | Библиотека очистки HTML. Прямое использование в приложении не подтверждено. |
| `@types/dompurify` | Пакет типов. Его наличие не доказывает обработку HTML. |

## Инструменты разработки

| Пакет | Применение |
| --- | --- |
| `typescript` | Проверяет типы результатов, например успех или отказ при ответе на приглашение. |
| `@types/node` | Описывает типы серверных объектов, например буфера документа. |
| `@types/react` | Типы свойств компонентов и состояния выбранных клиентов. |
| `@types/react-dom` | Описывает вызов портала для диалогового окна. |
| `tailwindcss` | Адаптивные стили кабинетов. |
| `@tailwindcss/postcss` | Связывает обработку Tailwind со сборкой CSS. |
| `eslint` | Статические проверки, включая неиспользуемые переменные. |
| `eslint-config-next` | Правила Next.js, например предупреждения для изображений. |
| `husky` | Локальная проверка типов перед коммитом. |
| `vitest` | Проверяет, что при повторном ответе уведомление тренеру не запрашивается снова. |

## Транзитивные пакеты

В дереве зависимостей ещё 500 уникальных имён. Для каждого пакета показаны его назначение и один путь от прямой зависимости. Один пакет может входить в несколько цепочек. Для платформенных сборок выбор зависит от системы и архитектуры. Перечень включает инструменты сборки и тестов.

<details>
<summary><strong>@supabase/ssr</strong> · Серверная сессия (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `cookie` | Чтение и запись cookie | @supabase/ssr → cookie |

</details>

<details>
<summary><strong>@supabase/supabase-js</strong> · Клиент данных (7)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@supabase/auth-js` | Аутентификация и сессии | @supabase/supabase-js → @supabase/auth-js |
| `@supabase/functions-js` | Клиент серверных функций | @supabase/supabase-js → @supabase/functions-js |
| `@supabase/phoenix` | JavaScript-клиент Phoenix для обмена событиями | @supabase/supabase-js → @supabase/realtime-js → @supabase/phoenix |
| `@supabase/postgrest-js` | Запросы к данным через PostgREST | @supabase/supabase-js → @supabase/postgrest-js |
| `@supabase/realtime-js` | Подписка на изменения и обмен сообщениями в реальном времени | @supabase/supabase-js → @supabase/realtime-js |
| `@supabase/storage-js` | Клиент файлового хранилища Supabase | @supabase/supabase-js → @supabase/storage-js |
| `iceberg-js` | Клиент REST-каталога Apache Iceberg | @supabase/supabase-js → @supabase/storage-js → iceberg-js |

</details>

<details>
<summary><strong>@tabler/icons-react</strong> · Иконки предпросмотра (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@tabler/icons` | Исходный набор значков SVG | @tabler/icons-react → @tabler/icons |

</details>

<details>
<summary><strong>@types/dompurify</strong> · Объявления типов (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@types/trusted-types` | Описания типов браузерного API Trusted Types | @types/dompurify → @types/trusted-types |

</details>

<details>
<summary><strong>ffmpeg-static</strong> · Подготовка видеоинструмента (12)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@derhuerst/http-basic` | HTTP, прокси и заголовки при установке | ffmpeg-static → @derhuerst/http-basic |
| `agent-base` | HTTP, прокси и заголовки при установке | ffmpeg-static → https-proxy-agent → agent-base |
| `buffer-from` | Буферы и потоки данных | ffmpeg-static → @derhuerst/http-basic → concat-stream → buffer-from |
| `caseless` | HTTP, прокси и заголовки при установке | ffmpeg-static → @derhuerst/http-basic → caseless |
| `concat-stream` | Буферы и потоки данных | ffmpeg-static → @derhuerst/http-basic → concat-stream |
| `env-paths` | Системные пути к данным, настройкам и кэшу | ffmpeg-static → env-paths |
| `http-response-object` | HTTP, прокси и заголовки при установке | ffmpeg-static → @derhuerst/http-basic → http-response-object |
| `https-proxy-agent` | HTTP, прокси и заголовки при установке | ffmpeg-static → https-proxy-agent |
| `inherits` | Типы, прототипы и совместимость среды JavaScript | ffmpeg-static → @derhuerst/http-basic → concat-stream → inherits |
| `parse-cache-control` | HTTP, прокси и заголовки при установке | ffmpeg-static → @derhuerst/http-basic → parse-cache-control |
| `progress` | Полоса хода операции в терминале | ffmpeg-static → progress |
| `typedarray` | Поддержка типизированных массивов в старых браузерах | ffmpeg-static → @derhuerst/http-basic → concat-stream → typedarray |

</details>

<details>
<summary><strong>framer-motion</strong> · Анимация вкладок (3)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `motion-dom` | Анимация свойств DOM-элементов | framer-motion → motion-dom |
| `motion-utils` | Вспомогательные функции для анимаций | framer-motion → motion-utils |
| `tslib` | Вспомогательные функции для преобразованного кода | framer-motion → tslib |

</details>

<details>
<summary><strong>mammoth</strong> · Импорт DOCX (24)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@xmldom/xmldom` | Чтение или формирование XML внутри документа | mammoth → @xmldom/xmldom |
| `argparse` | Разбор аргументов и настроек командной строки | mammoth → argparse |
| `base64-js` | Преобразование байтов в Base64 и обратно | mammoth → base64-js |
| `bluebird` | Очереди и асинхронная обработка | mammoth → bluebird |
| `core-util-is` | Типы, прототипы и совместимость среды JavaScript | mammoth → jszip → readable-stream → core-util-is |
| `dingbat-to-unicode` | Декодирование данных и символов документа | mammoth → dingbat-to-unicode |
| `duck` | Сопоставление значений с ожидаемыми образцами | mammoth → lop → duck |
| `immediate` | Очереди и асинхронная обработка | mammoth → jszip → lie → immediate |
| `isarray` | Определение типов и возможностей среды | mammoth → jszip → readable-stream → isarray |
| `jszip` | Распаковка и чтение контейнера документа | mammoth → jszip |
| `lie` | Очереди и асинхронная обработка | mammoth → jszip → lie |
| `lop` | Разбор текста по правилам грамматики | mammoth → lop |
| `option` | Тип для значения, которое может отсутствовать | mammoth → lop → option |
| `pako` | Распаковка и чтение контейнера документа | mammoth → jszip → pako |
| `path-is-absolute` | Поиск файлов и обработка путей | mammoth → path-is-absolute |
| `process-nextick-args` | Очереди и асинхронная обработка | mammoth → jszip → readable-stream → process-nextick-args |
| `readable-stream` | Буферы и потоки данных | mammoth → jszip → readable-stream |
| `safe-buffer` | Совместимый интерфейс Buffer для Node.js | mammoth → jszip → readable-stream → safe-buffer |
| `setimmediate` | Очереди и асинхронная обработка | mammoth → jszip → setimmediate |
| `sprintf-js` | Форматирование, сравнение и обработка строк | mammoth → argparse → sprintf-js |
| `string_decoder` | Декодирование данных и символов документа | mammoth → jszip → readable-stream → string_decoder |
| `underscore` | Преобразование значений и структур данных | mammoth → underscore |
| `util-deprecate` | Предупреждения об устаревших вызовах | mammoth → jszip → readable-stream → util-deprecate |
| `xmlbuilder` | Чтение или формирование XML внутри документа | mammoth → xmlbuilder |

</details>

<details>
<summary><strong>next</strong> · Сборка веб-приложения (18)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@next/env` | Загрузка переменных окружения из файлов .env в Next.js | next → @next/env |
| `@next/swc-darwin-arm64` | Вариант компилятора SWC для целевой платформы | next → @next/swc-darwin-arm64 |
| `@next/swc-darwin-x64` | Вариант компилятора SWC для целевой платформы | next → @next/swc-darwin-x64 |
| `@next/swc-linux-arm64-gnu` | Вариант компилятора SWC для целевой платформы | next → @next/swc-linux-arm64-gnu |
| `@next/swc-linux-arm64-musl` | Вариант компилятора SWC для целевой платформы | next → @next/swc-linux-arm64-musl |
| `@next/swc-linux-x64-gnu` | Вариант компилятора SWC для целевой платформы | next → @next/swc-linux-x64-gnu |
| `@next/swc-linux-x64-musl` | Вариант компилятора SWC для целевой платформы | next → @next/swc-linux-x64-musl |
| `@next/swc-win32-arm64-msvc` | Вариант компилятора SWC для целевой платформы | next → @next/swc-win32-arm64-msvc |
| `@next/swc-win32-x64-msvc` | Вариант компилятора SWC для целевой платформы | next → @next/swc-win32-x64-msvc |
| `@swc/helpers` | Вспомогательные функции для преобразованного кода | next → @swc/helpers |
| `baseline-browser-mapping` | Данные о совместимости платформ | next → baseline-browser-mapping |
| `caniuse-lite` | Данные о совместимости платформ | next → caniuse-lite |
| `client-only` | Обозначение модулей только для клиентского кода | next → styled-jsx → client-only |
| `nanoid` | Создание компактных идентификаторов | next → postcss → nanoid |
| `picocolors` | Оформление вывода инструментов | next → postcss → picocolors |
| `postcss` | Обработка стилей приложения | next → postcss |
| `source-map-js` | Карты соответствия исходного и собранного кода | next → postcss → source-map-js |
| `styled-jsx` | Обработка стилей приложения | next → styled-jsx |

</details>

<details>
<summary><strong>react-dom</strong> · Вывод интерфейса (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `scheduler` | Планирование задач React | react-dom → scheduler |

</details>

<details>
<summary><strong>sharp</strong> · Обработка изображений (30)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@emnapi/runtime` | Поддержка исполнения модулей WebAssembly | sharp → @img/sharp-freebsd-wasm32 → @img/sharp-wasm32 → @emnapi/runtime |
| `@img/colour` | Преобразование цветов | sharp → @img/colour |
| `@img/sharp-darwin-arm64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-darwin-arm64 |
| `@img/sharp-darwin-x64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-darwin-x64 |
| `@img/sharp-freebsd-wasm32` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-freebsd-wasm32 |
| `@img/sharp-libvips-darwin-arm64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-darwin-arm64 |
| `@img/sharp-libvips-darwin-x64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-darwin-x64 |
| `@img/sharp-libvips-linux-arm` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-arm |
| `@img/sharp-libvips-linux-arm64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-arm64 |
| `@img/sharp-libvips-linux-ppc64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-ppc64 |
| `@img/sharp-libvips-linux-riscv64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-riscv64 |
| `@img/sharp-libvips-linux-s390x` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-s390x |
| `@img/sharp-libvips-linux-x64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linux-x64 |
| `@img/sharp-libvips-linuxmusl-arm64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linuxmusl-arm64 |
| `@img/sharp-libvips-linuxmusl-x64` | Платформенная сборка libvips для обработки изображений | sharp → @img/sharp-libvips-linuxmusl-x64 |
| `@img/sharp-linux-arm` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-arm |
| `@img/sharp-linux-arm64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-arm64 |
| `@img/sharp-linux-ppc64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-ppc64 |
| `@img/sharp-linux-riscv64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-riscv64 |
| `@img/sharp-linux-s390x` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-s390x |
| `@img/sharp-linux-x64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linux-x64 |
| `@img/sharp-linuxmusl-arm64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linuxmusl-arm64 |
| `@img/sharp-linuxmusl-x64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-linuxmusl-x64 |
| `@img/sharp-wasm32` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-freebsd-wasm32 → @img/sharp-wasm32 |
| `@img/sharp-webcontainers-wasm32` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-webcontainers-wasm32 |
| `@img/sharp-win32-arm64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-win32-arm64 |
| `@img/sharp-win32-ia32` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-win32-ia32 |
| `@img/sharp-win32-x64` | Модуль Sharp под конкретную систему или архитектуру | sharp → @img/sharp-win32-x64 |
| `detect-libc` | Выбор версии и окружения для установки | sharp → detect-libc |
| `semver` | Выбор версии и окружения для установки | sharp → semver |

</details>

<details>
<summary><strong>usehooks-ts</strong> · Навигация в предпросмотре (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `lodash.debounce` | Объединение частых вызовов функции с задержкой | usehooks-ts → lodash.debounce |

</details>

<details>
<summary><strong>xlsx</strong> · Импорт таблиц (8)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `adler-32` | Контрольные суммы файлов | xlsx → adler-32 |
| `cfb` | Распаковка и чтение контейнера документа | xlsx → cfb |
| `codepage` | Декодирование данных и символов документа | xlsx → codepage |
| `crc-32` | Контрольные суммы файлов | xlsx → crc-32 |
| `frac` | Представление числа приближённой дробью | xlsx → ssf → frac |
| `ssf` | Форматирование значений ячеек электронных таблиц | xlsx → ssf |
| `wmf` | Разбор метафайлов Windows (WMF) | xlsx → wmf |
| `word` | Обработка форматов текстовых документов | xlsx → word |

</details>

<details>
<summary><strong>@tailwindcss/postcss</strong> · Сборка стилей (38)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@alloc/quick-lru` | Кэширование и хранение промежуточных значений | @tailwindcss/postcss → @alloc/quick-lru |
| `@emnapi/core` | Поддержка исполнения модулей WebAssembly | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @emnapi/core |
| `@emnapi/wasi-threads` | Поддержка исполнения модулей WebAssembly | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @emnapi/wasi-threads |
| `@jridgewell/gen-mapping` | Создание карты исходного кода | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/gen-mapping |
| `@jridgewell/remapping` | Объединение карт нескольких преобразований кода | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping |
| `@jridgewell/resolve-uri` | Разрешение относительного URI по базовому адресу | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/trace-mapping → @jridgewell/resolve-uri |
| `@jridgewell/trace-mapping` | Поиск исходной позиции по карте кода | @tailwindcss/postcss → @tailwindcss/node → @jridgewell/remapping → @jridgewell/trace-mapping |
| `@napi-rs/wasm-runtime` | Поддержка исполнения модулей WebAssembly | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @napi-rs/wasm-runtime |
| `@tailwindcss/node` | Интерфейс компилятора Tailwind для Node.js | @tailwindcss/postcss → @tailwindcss/node |
| `@tailwindcss/oxide` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide |
| `@tailwindcss/oxide-android-arm64` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-android-arm64 |
| `@tailwindcss/oxide-darwin-arm64` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-darwin-arm64 |
| `@tailwindcss/oxide-darwin-x64` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-darwin-x64 |
| `@tailwindcss/oxide-freebsd-x64` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-freebsd-x64 |
| `@tailwindcss/oxide-linux-arm-gnueabihf` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm-gnueabihf |
| `@tailwindcss/oxide-linux-arm64-gnu` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm64-gnu |
| `@tailwindcss/oxide-linux-arm64-musl` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-arm64-musl |
| `@tailwindcss/oxide-linux-x64-gnu` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-x64-gnu |
| `@tailwindcss/oxide-linux-x64-musl` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-linux-x64-musl |
| `@tailwindcss/oxide-wasm32-wasi` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi |
| `@tailwindcss/oxide-win32-arm64-msvc` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-win32-arm64-msvc |
| `@tailwindcss/oxide-win32-x64-msvc` | Поиск используемых классов Tailwind, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-win32-x64-msvc |
| `@tybys/wasm-util` | Поддержка исполнения модулей WebAssembly | @tailwindcss/postcss → @tailwindcss/oxide → @tailwindcss/oxide-wasm32-wasi → @tybys/wasm-util |
| `enhanced-resolve` | Разрешение импортов и загрузка зависимостей | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve |
| `graceful-fs` | Поиск файлов и обработка путей | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve → graceful-fs |
| `lightningcss` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss |
| `lightningcss-android-arm64` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-android-arm64 |
| `lightningcss-darwin-arm64` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-darwin-arm64 |
| `lightningcss-darwin-x64` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-darwin-x64 |
| `lightningcss-freebsd-x64` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-freebsd-x64 |
| `lightningcss-linux-arm-gnueabihf` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm-gnueabihf |
| `lightningcss-linux-arm64-gnu` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm64-gnu |
| `lightningcss-linux-arm64-musl` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-arm64-musl |
| `lightningcss-linux-x64-gnu` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-x64-gnu |
| `lightningcss-linux-x64-musl` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-linux-x64-musl |
| `lightningcss-win32-arm64-msvc` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-win32-arm64-msvc |
| `lightningcss-win32-x64-msvc` | Обработка CSS, включая платформенные сборки | @tailwindcss/postcss → @tailwindcss/node → lightningcss → lightningcss-win32-x64-msvc |
| `tapable` | Система подключаемых обработчиков для плагинов | @tailwindcss/postcss → @tailwindcss/node → enhanced-resolve → tapable |

</details>

<details>
<summary><strong>@types/node</strong> · Проверка типов сервера (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `undici-types` | Типы HTTP-клиента Undici | @types/node → undici-types |

</details>

<details>
<summary><strong>@types/react</strong> · Проверка типов UI (1)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `csstype` | Типы свойств и значений CSS | @types/react → csstype |

</details>

<details>
<summary><strong>eslint</strong> · Статический анализ (83)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@eslint-community/eslint-utils` | Правила линтера и анализ исходников | eslint → @eslint-community/eslint-utils |
| `@eslint-community/regexpp` | Синтаксический анализ регулярных выражений ECMAScript | eslint → @eslint-community/regexpp |
| `@eslint/config-array` | Правила линтера и анализ исходников | eslint → @eslint/config-array |
| `@eslint/config-helpers` | Правила линтера и анализ исходников | eslint → @eslint/config-helpers |
| `@eslint/core` | Правила линтера и анализ исходников | eslint → @eslint/core |
| `@eslint/eslintrc` | Правила линтера и анализ исходников | eslint → @eslint/eslintrc |
| `@eslint/js` | Правила линтера и анализ исходников | eslint → @eslint/js |
| `@eslint/object-schema` | Описание и объединение структур настроек | eslint → @eslint/config-array → @eslint/object-schema |
| `@eslint/plugin-kit` | Правила линтера и анализ исходников | eslint → @eslint/plugin-kit |
| `@humanfs/core` | Поиск файлов и обработка путей | eslint → @humanfs/node → @humanfs/core |
| `@humanfs/node` | Поиск файлов и обработка путей | eslint → @humanfs/node |
| `@humanfs/types` | Описания типов для файловых операций | eslint → @humanfs/node → @humanfs/types |
| `@humanwhocodes/module-importer` | Поиск файлов, путей и модулей | eslint → @humanwhocodes/module-importer |
| `@humanwhocodes/retry` | Повтор асинхронной операции после сбоя | eslint → @humanwhocodes/retry |
| `@types/estree` | Описания типов для статической проверки | eslint → @types/estree |
| `@types/json-schema` | Описания типов для статической проверки | eslint → @eslint/core → @types/json-schema |
| `acorn` | Синтаксический анализ и обход дерева кода | eslint → espree → acorn |
| `acorn-jsx` | Синтаксический анализ и обход дерева кода | eslint → espree → acorn-jsx |
| `ajv` | Схемы и проверка структуры данных | eslint → ajv |
| `ansi-styles` | ANSI-коды оформления для терминала | eslint → chalk → ansi-styles |
| `balanced-match` | Поиск парных ограничителей в строке | eslint → minimatch → brace-expansion → balanced-match |
| `brace-expansion` | Раскрытие вариантов в фигурных скобках | eslint → minimatch → brace-expansion |
| `callsites` | Получение стека мест вызова | eslint → @eslint/eslintrc → import-fresh → parent-module → callsites |
| `chalk` | Оформление вывода инструментов | eslint → chalk |
| `color-convert` | Преобразование цветовых моделей | eslint → chalk → ansi-styles → color-convert |
| `color-name` | Таблица имён цветов и значений RGB | eslint → chalk → ansi-styles → color-convert → color-name |
| `concat-map` | Преобразование значений и структур данных | eslint → minimatch → brace-expansion → concat-map |
| `cross-spawn` | Запуск и диагностика процессов | eslint → cross-spawn |
| `debug` | Диагностические сообщения с разделением по модулям | eslint → debug |
| `deep-is` | Сравнение значений и поиск похожих имён | eslint → optionator → deep-is |
| `escape-string-regexp` | Форматирование, сравнение и обработка строк | eslint → escape-string-regexp |
| `eslint-scope` | Правила линтера и анализ исходников | eslint → eslint-scope |
| `eslint-visitor-keys` | Правила линтера и анализ исходников | eslint → eslint-visitor-keys |
| `espree` | Синтаксический анализ и обход дерева кода | eslint → espree |
| `esquery` | Синтаксический анализ и обход дерева кода | eslint → esquery |
| `esrecurse` | Синтаксический анализ и обход дерева кода | eslint → eslint-scope → esrecurse |
| `estraverse` | Синтаксический анализ и обход дерева кода | eslint → eslint-scope → estraverse |
| `esutils` | Синтаксический анализ и обход дерева кода | eslint → esutils |
| `fast-deep-equal` | Сравнение значений и поиск похожих имён | eslint → fast-deep-equal |
| `fast-json-stable-stringify` | Чтение и сериализация структурированных данных | eslint → ajv → fast-json-stable-stringify |
| `fast-levenshtein` | Сравнение значений и поиск похожих имён | eslint → optionator → fast-levenshtein |
| `file-entry-cache` | Кэширование и хранение промежуточных значений | eslint → file-entry-cache |
| `find-up` | Поиск файлов и обработка путей | eslint → find-up |
| `flat-cache` | Кэширование и хранение промежуточных значений | eslint → file-entry-cache → flat-cache |
| `flatted` | Чтение и сериализация структурированных данных | eslint → file-entry-cache → flat-cache → flatted |
| `glob-parent` | Сопоставление файлов с шаблонами | eslint → glob-parent |
| `has-flag` | Проверка флага в аргументах командной строки | eslint → chalk → supports-color → has-flag |
| `ignore` | Сопоставление файлов с шаблонами | eslint → ignore |
| `import-fresh` | Разрешение импортов и загрузка зависимостей | eslint → @eslint/eslintrc → import-fresh |
| `imurmurhash` | Поэтапный расчёт MurmurHash3 | eslint → imurmurhash |
| `is-extglob` | Распознавание расширенных шаблонов glob | eslint → is-glob → is-extglob |
| `is-glob` | Проверка строки на шаблон glob | eslint → is-glob |
| `isexe` | Проверка, можно ли выполнить файл | eslint → cross-spawn → which → isexe |
| `jiti` | Загрузка JavaScript и TypeScript во время выполнения | eslint → jiti |
| `js-yaml` | Чтение и сериализация структурированных данных | eslint → @eslint/eslintrc → js-yaml |
| `json-buffer` | Чтение и сериализация структурированных данных | eslint → file-entry-cache → flat-cache → keyv → json-buffer |
| `json-schema-traverse` | Схемы и проверка структуры данных | eslint → ajv → json-schema-traverse |
| `json-stable-stringify-without-jsonify` | Чтение и сериализация структурированных данных | eslint → json-stable-stringify-without-jsonify |
| `keyv` | Кэширование и хранение промежуточных значений | eslint → file-entry-cache → flat-cache → keyv |
| `levn` | Разбор типизированных значений настроек | eslint → @eslint/plugin-kit → levn |
| `locate-path` | Поиск файлов и обработка путей | eslint → find-up → locate-path |
| `lodash.merge` | Преобразование значений и структур данных | eslint → lodash.merge |
| `minimatch` | Сопоставление файлов с шаблонами | eslint → minimatch |
| `ms` | Преобразование длительностей в миллисекунды и обратно | eslint → debug → ms |
| `natural-compare` | Форматирование, сравнение и обработка строк | eslint → natural-compare |
| `optionator` | Разбор аргументов и настроек командной строки | eslint → optionator |
| `p-limit` | Очереди и асинхронная обработка | eslint → find-up → locate-path → p-locate → p-limit |
| `p-locate` | Очереди и асинхронная обработка | eslint → find-up → locate-path → p-locate |
| `parent-module` | Разрешение импортов и загрузка зависимостей | eslint → @eslint/eslintrc → import-fresh → parent-module |
| `path-exists` | Поиск файлов и обработка путей | eslint → find-up → path-exists |
| `path-key` | Определение имени переменной PATH для текущей системы | eslint → cross-spawn → path-key |
| `prelude-ls` | Утилиты функционального программирования | eslint → optionator → prelude-ls |
| `punycode` | Обработка URI и доменных имён | eslint → ajv → uri-js → punycode |
| `resolve-from` | Разрешение импортов и загрузка зависимостей | eslint → @eslint/eslintrc → import-fresh → resolve-from |
| `shebang-command` | Запуск и диагностика процессов | eslint → cross-spawn → shebang-command |
| `shebang-regex` | Запуск и диагностика процессов | eslint → cross-spawn → shebang-command → shebang-regex |
| `strip-json-comments` | Чтение и сериализация структурированных данных | eslint → @eslint/eslintrc → strip-json-comments |
| `supports-color` | Проверка поддержки цвета в терминале | eslint → chalk → supports-color |
| `type-check` | Схемы и проверка структуры данных | eslint → optionator → type-check |
| `uri-js` | Обработка URI и доменных имён | eslint → ajv → uri-js |
| `which` | Поиск исполняемого файла в PATH | eslint → cross-spawn → which |
| `word-wrap` | Перенос текста на строки заданной ширины | eslint → optionator → word-wrap |
| `yocto-queue` | Очереди, потоки и управление выполнением | eslint → find-up → locate-path → p-locate → p-limit → yocto-queue |

</details>

<details>
<summary><strong>eslint-config-next</strong> · Проверка исходников Next.js (220)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@babel/code-frame` | Выделение проблемного фрагмента исходника в сообщении об ошибке | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/code-frame |
| `@babel/compat-data` | Данные совместимости для выбора плагинов Babel | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → @babel/compat-data |
| `@babel/core` | Координация преобразований Babel | eslint-config-next → eslint-plugin-react-hooks → @babel/core |
| `@babel/generator` | Преобразование дерева синтаксиса в текст программы | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/generator |
| `@babel/helper-compilation-targets` | Выбор целевых сред для компилятора | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets |
| `@babel/helper-globals` | Глобальные имена JavaScript для Babel | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/traverse → @babel/helper-globals |
| `@babel/helper-module-imports` | Разбор и преобразование синтаксиса JavaScript | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-module-transforms → @babel/helper-module-imports |
| `@babel/helper-module-transforms` | Разбор и преобразование синтаксиса JavaScript | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-module-transforms |
| `@babel/helper-string-parser` | Разбор и преобразование синтаксиса JavaScript | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/types → @babel/helper-string-parser |
| `@babel/helper-validator-identifier` | Проверка имён переменных и ключевых слов | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/code-frame → @babel/helper-validator-identifier |
| `@babel/helper-validator-option` | Проверка параметров Babel | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → @babel/helper-validator-option |
| `@babel/helpers` | Разбор и преобразование синтаксиса JavaScript | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helpers |
| `@babel/parser` | Разбор исходника в дерево синтаксиса | eslint-config-next → eslint-plugin-react-hooks → @babel/parser |
| `@babel/template` | Создание фрагментов дерева по шаблону | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/template |
| `@babel/traverse` | Обход и изменение узлов дерева синтаксиса | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/traverse |
| `@babel/types` | Создание и проверка типов узлов дерева | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/types |
| `@next/eslint-plugin-next` | Правила линтера и анализ исходников | eslint-config-next → @next/eslint-plugin-next |
| `@nodelib/fs.scandir` | Поиск файлов и обработка путей | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir |
| `@nodelib/fs.stat` | Поиск файлов и обработка путей | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.stat |
| `@nodelib/fs.walk` | Поиск файлов и обработка путей | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk |
| `@nolyfill/is-core-module` | Поиск файлов, путей и модулей | eslint-config-next → eslint-import-resolver-typescript → @nolyfill/is-core-module |
| `@rtsao/scc` | Поиск компонент сильной связности в графе | eslint-config-next → eslint-plugin-import → @rtsao/scc |
| `@types/json5` | Описания типов для статической проверки | eslint-config-next → eslint-plugin-import → tsconfig-paths → @types/json5 |
| `@typescript-eslint/eslint-plugin` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin |
| `@typescript-eslint/parser` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/parser |
| `@typescript-eslint/project-service` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree → @typescript-eslint/project-service |
| `@typescript-eslint/scope-manager` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/scope-manager |
| `@typescript-eslint/tsconfig-utils` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree → @typescript-eslint/tsconfig-utils |
| `@typescript-eslint/type-utils` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/type-utils |
| `@typescript-eslint/types` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/parser → @typescript-eslint/types |
| `@typescript-eslint/typescript-estree` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/typescript-estree |
| `@typescript-eslint/utils` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/utils |
| `@typescript-eslint/visitor-keys` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → @typescript-eslint/visitor-keys |
| `@unrs/resolver-binding-android-arm-eabi` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-android-arm-eabi |
| `@unrs/resolver-binding-android-arm64` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-android-arm64 |
| `@unrs/resolver-binding-darwin-arm64` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-darwin-arm64 |
| `@unrs/resolver-binding-darwin-x64` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-darwin-x64 |
| `@unrs/resolver-binding-freebsd-x64` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-freebsd-x64 |
| `@unrs/resolver-binding-linux-arm-gnueabihf` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm-gnueabihf |
| `@unrs/resolver-binding-linux-arm-musleabihf` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm-musleabihf |
| `@unrs/resolver-binding-linux-arm64-gnu` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm64-gnu |
| `@unrs/resolver-binding-linux-arm64-musl` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-arm64-musl |
| `@unrs/resolver-binding-linux-ppc64-gnu` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-ppc64-gnu |
| `@unrs/resolver-binding-linux-riscv64-gnu` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-riscv64-gnu |
| `@unrs/resolver-binding-linux-riscv64-musl` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-riscv64-musl |
| `@unrs/resolver-binding-linux-s390x-gnu` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-s390x-gnu |
| `@unrs/resolver-binding-linux-x64-gnu` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-x64-gnu |
| `@unrs/resolver-binding-linux-x64-musl` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-linux-x64-musl |
| `@unrs/resolver-binding-wasm32-wasi` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-wasm32-wasi |
| `@unrs/resolver-binding-win32-arm64-msvc` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-arm64-msvc |
| `@unrs/resolver-binding-win32-ia32-msvc` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-ia32-msvc |
| `@unrs/resolver-binding-win32-x64-msvc` | Платформенный модуль разрешения путей импорта | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → @unrs/resolver-binding-win32-x64-msvc |
| `aria-query` | Проверки доступности и разметки JSX | eslint-config-next → eslint-plugin-jsx-a11y → aria-query |
| `array-buffer-byte-length` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → array-buffer-byte-length |
| `array-includes` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes |
| `array.prototype.findlast` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → array.prototype.findlast |
| `array.prototype.findlastindex` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array.prototype.findlastindex |
| `array.prototype.flat` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array.prototype.flat |
| `array.prototype.flatmap` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array.prototype.flatmap |
| `array.prototype.tosorted` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → array.prototype.tosorted |
| `arraybuffer.prototype.slice` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → arraybuffer.prototype.slice |
| `ast-types-flow` | Типы Flow для узлов синтаксического дерева | eslint-config-next → eslint-plugin-jsx-a11y → ast-types-flow |
| `async-function` | Типы, прототипы и совместимость среды JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-async-function → async-function |
| `available-typed-arrays` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → available-typed-arrays |
| `axe-core` | Проверки доступности и разметки JSX | eslint-config-next → eslint-plugin-jsx-a11y → axe-core |
| `axobject-query` | Проверки доступности и разметки JSX | eslint-config-next → eslint-plugin-jsx-a11y → axobject-query |
| `braces` | Разбор и раскрытие фигурных скобок в шаблонах | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces |
| `browserslist` | Данные о совместимости платформ | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist |
| `call-bind` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → call-bind |
| `call-bind-apply-helpers` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → call-bind → call-bind-apply-helpers |
| `call-bound` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → call-bound |
| `damerau-levenshtein` | Сравнение значений и поиск похожих имён | eslint-config-next → eslint-plugin-jsx-a11y → damerau-levenshtein |
| `data-view-buffer` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-buffer |
| `data-view-byte-length` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-byte-length |
| `data-view-byte-offset` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → data-view-byte-offset |
| `define-data-property` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → define-properties → define-data-property |
| `define-properties` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → define-properties |
| `doctrine` | Разбор комментариев JSDoc | eslint-config-next → eslint-plugin-import → doctrine |
| `dunder-proto` | Типы, прототипы и совместимость среды JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-proto → dunder-proto |
| `electron-to-chromium` | Данные о совместимости платформ | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → electron-to-chromium |
| `emoji-regex` | Форматирование, сравнение и обработка строк | eslint-config-next → eslint-plugin-jsx-a11y → emoji-regex |
| `es-abstract` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract |
| `es-define-property` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → call-bind → es-define-property |
| `es-errors` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-import-resolver-node → resolve → es-errors |
| `es-iterator-helpers` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers |
| `es-object-atoms` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-object-atoms |
| `es-set-tostringtag` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → es-set-tostringtag |
| `es-shim-unscopables` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array.prototype.findlastindex → es-shim-unscopables |
| `es-to-primitive` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive |
| `escalade` | Поиск файлов, путей и модулей | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → update-browserslist-db → escalade |
| `eslint-import-resolver-node` | Поиск импортов по правилам Node.js | eslint-config-next → eslint-import-resolver-node |
| `eslint-import-resolver-typescript` | Поиск импортов с учётом настроек TypeScript | eslint-config-next → eslint-import-resolver-typescript |
| `eslint-module-utils` | Правила линтера и анализ исходников | eslint-config-next → eslint-plugin-import → eslint-module-utils |
| `eslint-plugin-import` | Правила линтера и анализ исходников | eslint-config-next → eslint-plugin-import |
| `eslint-plugin-jsx-a11y` | Статические проверки доступности JSX | eslint-config-next → eslint-plugin-jsx-a11y |
| `eslint-plugin-react` | Правила линтера и анализ исходников | eslint-config-next → eslint-plugin-react |
| `eslint-plugin-react-hooks` | Правила использования хуков React | eslint-config-next → eslint-plugin-react-hooks |
| `fast-glob` | Сопоставление файлов с шаблонами | eslint-config-next → @next/eslint-plugin-next → fast-glob |
| `fastq` | Очереди и асинхронная обработка | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → fastq |
| `fill-range` | Построение диапазонов чисел или букв | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range |
| `for-each` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-length → for-each |
| `function-bind` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → hasown → function-bind |
| `function.prototype.name` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → function.prototype.name |
| `functions-have-names` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → string.prototype.matchall → set-function-name → functions-have-names |
| `generator-function` | Типы, прототипы и совместимость среды JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-generator-function → generator-function |
| `gensync` | Синхронный и асинхронный вызов функций на основе генераторов | eslint-config-next → eslint-plugin-react-hooks → @babel/core → gensync |
| `get-intrinsic` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → get-intrinsic |
| `get-proto` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → get-proto |
| `get-symbol-description` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → get-symbol-description |
| `get-tsconfig` | Анализ TypeScript и его конфигурации | eslint-config-next → eslint-import-resolver-typescript → get-tsconfig |
| `globals` | Списки глобальных имён для разных сред JavaScript | eslint-config-next → globals |
| `globalthis` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → globalthis |
| `gopd` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → gopd |
| `has-bigints` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → has-bigints |
| `has-property-descriptors` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-property-descriptors |
| `has-proto` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-proto |
| `has-symbols` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-react → es-iterator-helpers → has-symbols |
| `has-tostringtag` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → is-string → has-tostringtag |
| `hasown` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → hasown |
| `hermes-estree` | Описания дерева ESTree для Hermes | eslint-config-next → eslint-plugin-react-hooks → hermes-parser → hermes-estree |
| `hermes-parser` | Разбор и преобразование синтаксиса JavaScript | eslint-config-next → eslint-plugin-react-hooks → hermes-parser |
| `internal-slot` | Типы, прототипы и совместимость среды JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → internal-slot |
| `is-array-buffer` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-array-buffer |
| `is-async-function` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-async-function |
| `is-bigint` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-bigint |
| `is-boolean-object` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-boolean-object |
| `is-bun-module` | Определение встроенного модуля Bun или поддерживаемого модуля Node.js | eslint-config-next → eslint-import-resolver-typescript → is-bun-module |
| `is-callable` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-callable |
| `is-core-module` | Проверка встроенного модуля Node.js | eslint-config-next → eslint-import-resolver-node → is-core-module |
| `is-data-view` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-data-view |
| `is-date-object` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive → is-date-object |
| `is-finalizationregistry` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-finalizationregistry |
| `is-generator-function` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → is-generator-function |
| `is-map` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-map |
| `is-negative-zero` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-negative-zero |
| `is-number` | Проверка, представляет ли значение число | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range → to-regex-range → is-number |
| `is-number-object` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive → is-number-object |
| `is-regex` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-jsx-a11y → safe-regex-test → is-regex |
| `is-set` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-set |
| `is-shared-array-buffer` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-shared-array-buffer |
| `is-string` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → is-string |
| `is-symbol` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → es-to-primitive → is-symbol |
| `is-typed-array` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-typed-array |
| `is-weakmap` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-weakmap |
| `is-weakref` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → is-weakref |
| `is-weakset` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection → is-weakset |
| `iterator.prototype` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → es-iterator-helpers → iterator.prototype |
| `js-tokens` | Разбиение кода JavaScript на лексемы | eslint-config-next → eslint-plugin-react → prop-types → loose-envify → js-tokens |
| `jsesc` | Экранирование значений для записи в JavaScript | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/generator → jsesc |
| `json5` | Чтение и сериализация структурированных данных | eslint-config-next → eslint-plugin-import → tsconfig-paths → json5 |
| `jsx-ast-utils` | Проверки доступности и разметки JSX | eslint-config-next → eslint-plugin-jsx-a11y → jsx-ast-utils |
| `language-subtag-registry` | Реестр частей языковых тегов | eslint-config-next → eslint-plugin-jsx-a11y → language-tags → language-subtag-registry |
| `language-tags` | Разбор и проверка языковых тегов | eslint-config-next → eslint-plugin-jsx-a11y → language-tags |
| `loose-envify` | Определение и подстановка параметров среды | eslint-config-next → eslint-plugin-react → prop-types → loose-envify |
| `lru-cache` | Кэширование и хранение промежуточных значений | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → lru-cache |
| `math-intrinsics` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → math-intrinsics |
| `merge2` | Очереди, потоки и управление выполнением | eslint-config-next → @next/eslint-plugin-next → fast-glob → merge2 |
| `micromatch` | Сопоставление файлов с шаблонами | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch |
| `minimist` | Разбор аргументов и настроек командной строки | eslint-config-next → eslint-plugin-import → tsconfig-paths → minimist |
| `napi-postinstall` | Выбор версии и окружения для установки | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver → napi-postinstall |
| `node-exports-info` | Разрешение импортов и загрузка зависимостей | eslint-config-next → eslint-import-resolver-node → resolve → node-exports-info |
| `node-releases` | Данные о совместимости платформ | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → node-releases |
| `object-assign` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → prop-types → object-assign |
| `object-inspect` | Текстовое представление объектов JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → object-inspect |
| `object-keys` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-import-resolver-node → resolve → object-keys |
| `object.assign` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-jsx-a11y → jsx-ast-utils → object.assign |
| `object.entries` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → object.entries |
| `object.fromentries` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → object.fromentries |
| `object.groupby` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → object.groupby |
| `object.values` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → object.values |
| `own-keys` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → own-keys |
| `path-parse` | Поиск файлов и обработка путей | eslint-config-next → eslint-import-resolver-node → resolve → path-parse |
| `possible-typed-array-names` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → available-typed-arrays → possible-typed-array-names |
| `prop-types` | Проверка свойств компонентов при выполнении | eslint-config-next → eslint-plugin-react → prop-types |
| `queue-microtask` | Очереди и асинхронная обработка | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir → run-parallel → queue-microtask |
| `react-is` | Определение типов элементов React | eslint-config-next → eslint-plugin-react → prop-types → react-is |
| `reflect.getprototypeof` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof |
| `regexp.prototype.flags` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → string.prototype.matchall → regexp.prototype.flags |
| `resolve` | Разрешение импортов и загрузка зависимостей | eslint-config-next → eslint-import-resolver-node → resolve |
| `resolve-pkg-maps` | Разрешение импортов и загрузка зависимостей | eslint-config-next → eslint-import-resolver-typescript → get-tsconfig → resolve-pkg-maps |
| `reusify` | Повторное использование объектов и функций | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → fastq → reusify |
| `run-parallel` | Очереди и асинхронная обработка | eslint-config-next → @next/eslint-plugin-next → fast-glob → @nodelib/fs.walk → @nodelib/fs.scandir → run-parallel |
| `safe-array-concat` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → safe-array-concat |
| `safe-push-apply` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → safe-push-apply |
| `safe-regex-test` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-jsx-a11y → safe-regex-test |
| `set-function-length` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → call-bind → set-function-length |
| `set-function-name` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → string.prototype.matchall → set-function-name |
| `set-proto` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → set-proto |
| `side-channel` | Хранение дополнительных сведений по ключу вне самого объекта | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel |
| `side-channel-list` | Связывание ключей со значениями через список | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-list |
| `side-channel-map` | Связывание ключей со значениями через Map | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-map |
| `side-channel-weakmap` | Связывание объектов со значениями через WeakMap | eslint-config-next → eslint-plugin-react → string.prototype.matchall → side-channel → side-channel-weakmap |
| `stable-hash` | Стабильный ключ по значению JavaScript | eslint-config-next → eslint-import-resolver-typescript → stable-hash |
| `stop-iteration-iterator` | Типы, прототипы и совместимость среды JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → stop-iteration-iterator |
| `string.prototype.includes` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-jsx-a11y → string.prototype.includes |
| `string.prototype.matchall` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → string.prototype.matchall |
| `string.prototype.repeat` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-react → string.prototype.repeat |
| `string.prototype.trim` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → string.prototype.trim |
| `string.prototype.trimend` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → string.prototype.trimend |
| `string.prototype.trimstart` | Совместимость встроенных операций JavaScript | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → string.prototype.trimstart |
| `strip-bom` | Удаление маркера порядка байтов из текста | eslint-config-next → eslint-plugin-import → tsconfig-paths → strip-bom |
| `supports-preserve-symlinks-flag` | Проверка поддержки флага --preserve-symlinks в Node.js | eslint-config-next → eslint-import-resolver-node → resolve → supports-preserve-symlinks-flag |
| `to-regex-range` | Регулярное выражение для диапазона чисел | eslint-config-next → @next/eslint-plugin-next → fast-glob → micromatch → braces → fill-range → to-regex-range |
| `ts-api-utils` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint → @typescript-eslint/eslint-plugin → ts-api-utils |
| `tsconfig-paths` | Анализ TypeScript и его конфигурации | eslint-config-next → eslint-plugin-import → tsconfig-paths |
| `typed-array-buffer` | Получение буфера типизированного массива | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-buffer |
| `typed-array-byte-length` | Длина типизированного массива в байтах | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-length |
| `typed-array-byte-offset` | Смещение типизированного массива в буфере | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset |
| `typed-array-length` | Количество элементов типизированного массива | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-length |
| `typescript-eslint` | Анализ TypeScript и его конфигурации | eslint-config-next → typescript-eslint |
| `unbox-primitive` | Извлечение примитивного значения из объекта-обёртки | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive |
| `unrs-resolver` | Разрешение импортов и загрузка зависимостей | eslint-config-next → eslint-import-resolver-typescript → unrs-resolver |
| `update-browserslist-db` | Данные о совместимости платформ | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → browserslist → update-browserslist-db |
| `which-boxed-primitive` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → unbox-primitive → which-boxed-primitive |
| `which-builtin-type` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type |
| `which-collection` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → typed-array-byte-offset → reflect.getprototypeof → which-builtin-type → which-collection |
| `which-typed-array` | Определение типов и возможностей среды | eslint-config-next → eslint-plugin-import → array-includes → es-abstract → which-typed-array |
| `yallist` | Двусвязный список | eslint-config-next → eslint-plugin-react-hooks → @babel/core → @babel/helper-compilation-targets → lru-cache → yallist |
| `zod` | Схемы и проверка структуры данных | eslint-config-next → eslint-plugin-react-hooks → zod |
| `zod-validation-error` | Схемы и проверка структуры данных | eslint-config-next → eslint-plugin-react-hooks → zod-validation-error |

</details>

<details>
<summary><strong>vitest</strong> · Локальные тесты (50)</summary>

| Пакет | Назначение | Путь от прямого пакета |
| --- | --- | --- |
| `@jridgewell/sourcemap-codec` | Кодирование и чтение записей карт исходного кода | vitest → magic-string → @jridgewell/sourcemap-codec |
| `@oxc-project/types` | Описания типов узлов синтаксического дерева Oxc | vitest → vite → rolldown → @oxc-project/types |
| `@rolldown/binding-android-arm64` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-android-arm64 |
| `@rolldown/binding-darwin-arm64` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-darwin-arm64 |
| `@rolldown/binding-darwin-x64` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-darwin-x64 |
| `@rolldown/binding-freebsd-x64` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-freebsd-x64 |
| `@rolldown/binding-linux-arm-gnueabihf` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-arm-gnueabihf |
| `@rolldown/binding-linux-arm64-gnu` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-arm64-gnu |
| `@rolldown/binding-linux-arm64-musl` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-arm64-musl |
| `@rolldown/binding-linux-ppc64-gnu` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-ppc64-gnu |
| `@rolldown/binding-linux-s390x-gnu` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-s390x-gnu |
| `@rolldown/binding-linux-x64-gnu` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-x64-gnu |
| `@rolldown/binding-linux-x64-musl` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-linux-x64-musl |
| `@rolldown/binding-openharmony-arm64` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-openharmony-arm64 |
| `@rolldown/binding-wasm32-wasi` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-wasm32-wasi |
| `@rolldown/binding-win32-arm64-msvc` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-win32-arm64-msvc |
| `@rolldown/binding-win32-x64-msvc` | Платформенная привязка сборщика Rolldown | vitest → vite → rolldown → @rolldown/binding-win32-x64-msvc |
| `@rolldown/pluginutils` | Утилиты разработки плагинов Rolldown | vitest → vite → rolldown → @rolldown/pluginutils |
| `@standard-schema/spec` | Схемы и проверка структуры данных | vitest → @vitest/expect → @standard-schema/spec |
| `@types/chai` | Описания типов для статической проверки | vitest → @vitest/expect → @types/chai |
| `@types/deep-eql` | Описания типов для статической проверки | vitest → @vitest/expect → @types/chai → @types/deep-eql |
| `@vitest/expect` | Проверка ожиданий в тестах | vitest → @vitest/expect |
| `@vitest/mocker` | Подмена модулей в тестах | vitest → @vitest/mocker |
| `@vitest/pretty-format` | Преобразование значений в читаемый текст для тестов | vitest → @vitest/pretty-format |
| `@vitest/runner` | Запуск наборов тестов Vitest | vitest → @vitest/runner |
| `@vitest/snapshot` | Сохранение и сравнение тестовых снимков | vitest → @vitest/snapshot |
| `@vitest/spy` | Подмена функций и наблюдение за вызовами | vitest → @vitest/spy |
| `@vitest/utils` | Общие утилиты Vitest | vitest → @vitest/utils |
| `assertion-error` | Тип ошибки проваленной проверки | vitest → @vitest/expect → @types/chai → assertion-error |
| `chai` | Библиотека проверок ожидаемых результатов | vitest → @vitest/expect → chai |
| `convert-source-map` | Преобразование форматов карт исходного кода | vitest → @vitest/utils → convert-source-map |
| `es-module-lexer` | Синтаксический анализ и обход дерева кода | vitest → es-module-lexer |
| `estree-walker` | Синтаксический анализ и обход дерева кода | vitest → @vitest/mocker → estree-walker |
| `expect-type` | Проверка типов TypeScript в тестах | vitest → expect-type |
| `fdir` | Поиск файлов и обработка путей | vitest → tinyglobby → fdir |
| `fsevents` | Наблюдение за изменениями файлов в macOS | vitest → vite → fsevents |
| `magic-string` | Правка строк с сохранением соответствия исходным позициям | vitest → magic-string |
| `obug` | Отладочный вывод JavaScript | vitest → obug |
| `pathe` | Поиск файлов, путей и модулей | vitest → pathe |
| `picomatch` | Сопоставление файлов с шаблонами | vitest → picomatch |
| `rolldown` | Загрузка, преобразование и сборка модулей | vitest → vite → rolldown |
| `siginfo` | Вызов обработчика при сигналах SIGINFO или SIGUSR1 | vitest → why-is-node-running → siginfo |
| `stackback` | Получение кадров стека ошибки | vitest → why-is-node-running → stackback |
| `std-env` | Определение и подстановка параметров среды | vitest → std-env |
| `tinybench` | Сравнение времени выполнения коротких операций | vitest → tinybench |
| `tinyexec` | Запуск и диагностика процессов | vitest → tinyexec |
| `tinyglobby` | Сопоставление файлов с шаблонами | vitest → tinyglobby |
| `tinyrainbow` | Оформление вывода инструментов | vitest → tinyrainbow |
| `vite` | Загрузка, преобразование и сборка модулей | vitest → vite |
| `why-is-node-running` | Поиск ресурсов, удерживающих процесс Node.js открытым | vitest → why-is-node-running |

</details>

[Вернуться к обзору CoachFlow](README.md)
