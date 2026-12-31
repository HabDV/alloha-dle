# Alloha API — независимое описание API

> Этот документ описывает HTTP API так, как оно фактически вызывается в предоставленном архиве интеграции. Он намеренно не зависит от DataLife Engine: здесь нет xfields, таблиц DLE, плагинов, шаблонов или логики публикаций.
>
> Это **наблюдаемый контракт клиента**, а не подтвержденная официальная спецификация поставщика API. Непроверенные параметры и ответы явно отмечены.

## 1. Назначение

Alloha API используется клиентом для:

- поиска медиаматериала по названию;
- получения карточки по Kinopoisk ID;
- получения каталогов по категориям;
- получения списка последних обновленных материалов;
- получения данных о плеере и трейлере;
- получения метаданных фильма/сериала;
- проверки доступности API и токена.

API возвращает JSON. Во всех найденных вызовах используется HTTPS и базовый хост `api.apbugall.org`.

## 2. Базовый URL и транспорт

```text
Base URL: https://api.apbugall.org/
Health:   https://api.apbugall.org/health/
Method:   GET (все исследованные запросы)
Format:   JSON (основные API-вызовы)
Auth:     query parameter token
```

В архиве клиент формирует GET-запросы с параметрами в URL. Параметр `token` используется во всех основных методах.

**Важно:** при использовании query token может попасть в proxy/access-логи, историю URL, трассировки и сообщения об ошибках. Не публикуйте его и маскируйте в логах. Для собственной реализации предпочтительно использовать безопасное хранение секрета и не выводить полный URL.

## 3. Аутентификация

Параметр:

| Имя | Тип | Назначение |
|---|---|---|
| `token` | string | API-токен клиента |

Наблюдаемый формат:

```http
GET /?token=REDACTED&kp=301 HTTP/1.1
Host: api.apbugall.org
Accept: application/json
```

Точное поведение API при отсутствующем, просроченном или недействительном token в архиве не документировано. Проверка health endpoint вызывается с тем же token.

## 4. Методы, обнаруженные в исходном коде

### 4.1 Получить карточку по Kinopoisk ID

```http
GET /?token={TOKEN}&kp={KINopoisk_ID}
```

Пример:

```bash
curl --get 'https://api.apbugall.org/' \
  --data-urlencode 'token=YOUR_TOKEN' \
  --data-urlencode 'kp=301'
```

Параметр `kp` преобразуется клиентом в целое число.

Назначение: получить одну карточку. Вызовы этого метода обнаружены в `parse.php`, `grab.php` и `ajax.php`.

Возможные бизнес-сценарии клиента:
- получить полную карточку;
- прочитать адрес iframe-плеера;
- прочитать iframe трейлера;
- получить сезоны/эпизоды и актуальный номер серии.

### 4.2 Поиск по названию

```http
GET /?token={TOKEN}&name={URL_ENCODED_NAME}
```

Пример:

```bash
curl --get 'https://api.apbugall.org/' \
  --data-urlencode 'token=YOUR_TOKEN' \
  --data-urlencode 'name=The Matrix'
```

В архиве этот поиск применяется, когда входная строка не является числом. Клиент ожидает, что `data` содержит список результатов.

### 4.3 Поиск через list + name

```http
GET /?token={TOKEN}&list&name={URL_ENCODED_NAME}
```

Пример:

```bash
curl --get 'https://api.apbugall.org/' \
  --data-urlencode 'token=YOUR_TOKEN' \
  --data-urlencode 'list=' \
  --data-urlencode 'name=The Matrix'
```

Это отдельная форма запроса, присутствующая в `parse.php`. В коде она также используется для поиска по названию. Не следует считать её эквивалентной `name=...` без проверки поведения сервера: архив использует обе формы.

### 4.4 Получить каталог по типу

```http
GET /?token={TOKEN}&list={TYPE}
```

Обнаруженные значения `TYPE`:

| Значение | Назначение, следующее из клиентских имен |
|---|---|
| `movie` | Фильмы |
| `serial` | Сериалы |
| `anime` | Аниме |
| `anime-serial` | Аниме-сериалы |
| `tv-show` | Телешоу |

Пример:

```bash
curl --get 'https://api.apbugall.org/' \
  --data-urlencode 'token=YOUR_TOKEN' \
  --data-urlencode 'list=movie'
```

Код клиента обрабатывает результат постранично и ожидает поле `next_page` в ответе.

### 4.5 Дополнительные фильтры рейтингов

При получении каталога код может добавить:

| Параметр | Значение |
|---|---|
| `rating_kp` | Порог/значение рейтинга Кинопоиска из конфигурации клиента |
| `rating_imdb` | Порог/значение рейтинга IMDb из конфигурации клиента |

Пример наблюдаемой формы:

```http
GET /?token={TOKEN}&list=movie&rating_kp={VALUE}&rating_imdb={VALUE}
```

Точные диапазоны, операторы сравнения и допустимые значения в исходном архиве не определены. Не трактуйте их как гарантированное «минимум» или «равно» без документации поставщика.

### 4.6 Последние обновления

```http
GET /?token={TOKEN}&last={TYPE}&order=date&page={PAGE}
```

Поддерживаемые клиентом типы:

- `serial`
- `movie`
- `anime`
- `anime-serial`
- `tv-show`

Пример:

```bash
curl --get 'https://api.apbugall.org/' \
  --data-urlencode 'token=YOUR_TOKEN' \
  --data-urlencode 'last=serial' \
  --data-urlencode 'order=date' \
  --data-urlencode 'page=1'
```

Клиент получает несколько страниц для каждого типа и использует идентификатор `id_kp` для дедупликации элементов. В результатах последней ленты встречаются также `token_movie`, `quality`, `iframe_trailer`, `instream_ads`, `episode` и `season`.

### 4.7 Health check

```http
GET /health/?token={TOKEN}
```

Пример:

```bash
curl --get 'https://api.apbugall.org/health/' \
  --data-urlencode 'token=YOUR_TOKEN'
```

Этот URL встречается в XML-установщиках обеих новых веток DLE как ссылка проверки API.

**Неизвестно из архива:** точная JSON-схема health-ответа, значения статусов, HTTP-коды ошибок и наличие дополнительных полей. Проверяйте их на тестовом токене; не считайте любой HTTP 200 подтверждением валидности учетной записи без анализа тела ответа.

## 5. Формат JSON-ответа

### 5.1 Общая обертка

Клиент обращается к следующим верхнеуровневым полям:

```json
{
  "status": "success",
  "data": {},
  "next_page": null
}
```

Для ошибок клиент ожидает:

```json
{
  "status": "error",
  "error_info": "описание ошибки"
}
```

Это иллюстративные формы, собранные по обращениям клиента. Точные типы `status`, `data` и `next_page`, полный набор вариантов ошибок и HTTP-коды необходимо подтвердить на реальном ответе API.

### 5.2 Объект карточки

В коде использованы следующие поля карточки:

| Поле | Назначение по имени/использованию |
|---|---|
| `id_kp` | Kinopoisk ID |
| `id_imdb` | IMDb ID |
| `id_tmdb` | TMDb ID |
| `id_world_art` | World-Art ID |
| `name` | Основное название |
| `original_name` | Оригинальное название |
| `alternative_name` | Альтернативное название |
| `year` | Год |
| `category` | Код категории, смысл кодов нужно сверять по данным API |
| `poster` | URL постера |
| `description` | Описание |
| `tagline` | Слоган |
| `country` | Страны |
| `genre` | Жанры |
| `actors` | Актеры |
| `directors` | Режиссеры |
| `producers` | Продюсеры |
| `premiere` | Дата премьеры |
| `premiere_ru` | Дата локальной премьеры |
| `time` | Длительность |
| `rating_kp` | Рейтинг Кинопоиска |
| `rating_imdb` | Рейтинг IMDb |
| `rating_mpaa` | Возрастной/MPAA-рейтинг |
| `age_restrictions` | Возрастные ограничения |
| `quality` | Качество/релизная метка |
| `translation` | Перевод/озвучка |
| `iframe` | Код/URL плеера |
| `iframe_trailer` | Код/URL трейлера |
| `ads` | Признак рекламы/рекламного режима |
| `instream_ads` | Поле, используемое клиентом как данные in-stream рекламы |
| `seasons_count` | Количество/номер последнего сезона (в контексте клиента) |
| `last_episode` | Номер последнего эпизода |
| `seasons` | Структура сезонов и эпизодов |
| `status` | Статус внутри объекта ответа/ошибки |

Некоторые поля встречаются только в части операций. Наличие поля в клиентском коде не означает, что API всегда возвращает его или что оно обязательно для каждой карточки.

### 5.3 Элемент каталога и ленты последних обновлений

В списках клиент читает, среди прочего:

- `id_kp`;
- `name`;
- `original_name`;
- `year`;
- `quality`;
- `token_movie`;
- `iframe_trailer`;
- `instream_ads`;
- `episode`;
- `season`;
- `translation`.

Не все перечисленные поля обязательно присутствуют в каждом типе каталога.

## 6. Пагинация

В методе `list={TYPE}` клиент читает `next_page` и строит следующий URL, добавляя `page={next_page}`.

Условный ответ:

```json
{
  "status": "success",
  "data": [
    {
      "id_kp": 301,
      "name": "Example title",
      "original_name": "Example title",
      "year": 1999
    }
  ],
  "next_page": 2
}
```

На последней странице клиент ожидает пустое/отсутствующее значение `next_page` и завершает итерацию. В другом сценарии `last` клиент запрашивает страницы 1 и 2 для каждого типа — это ограничение конкретной реализации клиента, а не доказанный лимит API.

## 7. Сезоны и эпизоды

Код карточки проверяет `seasons_count`, `last_episode` и вложенную структуру `seasons`. Из первого элемента массива сезонов он читает коллекцию `episodes`.

Смысловая схема:

```json
{
  "seasons_count": 2,
  "last_episode": 8,
  "seasons": [
    {
      "episodes": [
        { "episode": 1 },
        { "episode": 2 }
      ]
    }
  ]
}
```

Пример приведен для понимания вложенности, а не как точная схема поставщика. Имена полей каждого сезона/эпизода и типы значений нужно зафиксировать по полному ответу API.

## 8. Ошибки и обработка ответов

В коде обнаружены проверки:

- не удалось декодировать JSON;
- `status == "error"`;
- `error_info` содержит текст ошибки;
- `data` пусто/не содержит результатов;
- в отдельных операциях отсутствует `iframe` или `iframe_trailer`.

Рекомендуемый алгоритм независимого клиента:

1. Проверить сетевую ошибку/таймаут.
2. Проверить HTTP status code.
3. Проверить Content-Type и возможность JSON decode.
4. Проверить верхнеуровневый `status`.
5. При ошибке сохранить `error_info`, не раскрывая token.
6. Проверить, что `data` соответствует ожидаемому типу (object или array) для данного метода.
7. Обрабатывать отсутствующие поля как optional, а не как гарантированное значение.

Точная таблица кодов ошибок поставщика в архиве не найдена.

## 9. Практические примеры на Python

Пример общего GET-клиента с таймаутом, TLS-проверкой и сокрытием токена в логах:

```python
from __future__ import annotations

import os
from typing import Any

import requests

BASE_URL = "https://api.apbugall.org/"
API_TOKEN = os.environ["ALLOHA_API_TOKEN"]


class AllohaApiError(RuntimeError):
    pass


def call_api(**params: str | int) -> dict[str, Any]:
    query = {"token": API_TOKEN, **params}

    try:
        response = requests.get(
            BASE_URL,
            params=query,
            timeout=(10, 30),
            headers={"Accept": "application/json"},
        )
        response.raise_for_status()
    except requests.RequestException as exc:
        # Не печатайте response.url: он содержит token.
        raise AllohaApiError("Alloha API transport error") from exc

    try:
        payload = response.json()
    except ValueError as exc:
        raise AllohaApiError("Alloha API returned invalid JSON") from exc

    if not isinstance(payload, dict):
        raise AllohaApiError("Unexpected API response type")

    if payload.get("status") == "error":
        message = payload.get("error_info") or "Unknown API error"
        raise AllohaApiError(str(message))

    return payload


def get_by_kinopoisk_id(kp_id: int) -> dict[str, Any]:
    if kp_id <= 0:
        raise ValueError("kp_id must be positive")
    payload = call_api(kp=kp_id)
    data = payload.get("data")
    if not isinstance(data, dict):
        raise AllohaApiError("Expected a single card object in data")
    return data


def search_by_name(name: str) -> list[dict[str, Any]]:
    if not name.strip():
        raise ValueError("name must not be empty")
    payload = call_api(name=name.strip())
    data = payload.get("data")
    if isinstance(data, dict):
        return [data]
    if isinstance(data, list):
        return [item for item in data if isinstance(item, dict)]
    return []


def list_movies(page: int = 1) -> dict[str, Any]:
    if page < 1:
        raise ValueError("page must be >= 1")
    return call_api(list="movie", page=page)


if __name__ == "__main__":
    # Set ALLOHA_API_TOKEN in the process environment.
    movies = list_movies(page=1)
    print("status:", movies.get("status"))
    print("items:", len(movies.get("data", [])))
```

Зависимость для примера:

```bash
python -m pip install requests
export ALLOHA_API_TOKEN='YOUR_TOKEN'
python example.py
```

Это пример независимого клиента; он не является частью предоставленного исходного кода.

## 10. Примеры на cURL

Получить карточку:

```bash
curl --fail-with-body --get 'https://api.apbugall.org/' \
  --data-urlencode "token=$ALLOHA_API_TOKEN" \
  --data-urlencode 'kp=301'
```

Найти по названию:

```bash
curl --fail-with-body --get 'https://api.apbugall.org/' \
  --data-urlencode "token=$ALLOHA_API_TOKEN" \
  --data-urlencode 'name=The Matrix'
```

Получить последние релизы сериалов:

```bash
curl --fail-with-body --get 'https://api.apbugall.org/' \
  --data-urlencode "token=$ALLOHA_API_TOKEN" \
  --data-urlencode 'last=serial' \
  --data-urlencode 'order=date' \
  --data-urlencode 'page=1'
```

Проверить health endpoint:

```bash
curl --fail-with-body --get 'https://api.apbugall.org/health/' \
  --data-urlencode "token=$ALLOHA_API_TOKEN"
```

Не вставляйте настоящий токен в команду, если shell history сохраняется в общем или небезопасном окружении.

## 11. Что API-архив не позволяет утверждать

В коде архива отсутствуют достаточные сведения, чтобы достоверно описать:

- официальную OpenAPI/Swagger-схему;
- полный перечень методов и параметров;
- точные HTTP-коды и коды ошибок;
- rate limits и квоты;
- гарантии стабильности и SLA;
- полный формат каждого объекта сезона/эпизода;
- сортировки и диапазоны рейтингов;
- официальную семантику `category`, `ads`, `quality`;
- формат health-ответа;
- правила лицензирования и коммерческого использования API.

Для этих пунктов нужен официальный документ поставщика либо обезличенные реальные ответы API.

## 12. Происхождение описания

Основные наблюдения взяты из предоставленного архива:

- `Dle 11x/engine/alloha/parse.php` — поиск по названию, запрос карточки и чтение iframe/trailer.
- `Dle 11x/engine/alloha/grab.php` — каталоги по типам, рейтинговые параметры, last feed, пагинация и поля карточки.
- `Dle 11x/engine/alloha/class.php` — обработка `data`, `status`, `error_info`, `next_page`.
- `Dle 11x/engine/alloha/ajax.php` — получение iframe/trailer по Kinopoisk ID.
- `Dle 11x/engine/alloha/func.php` — cURL transport, таймауты и TLS-настройки.
- `DLE 13-22x/install_13_19_dle.xml` и `install_22_dle.xml` — health endpoint.

Ни один из этих пунктов не требует DataLife Engine для понимания или использования описанных HTTP-запросов.
