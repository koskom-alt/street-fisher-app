# Исследование: стек MobileApp (PWA)

Задача: [#2 «Исследовать стек MobileApp»](https://github.com/koskom-alt/street-fisher-app/issues/2). Факты собраны 2026-12-08. Документ ничего не решает: вопрос Q-15 закроют после прототипов (#3) и разговора с пользователем (#4).

Каждое утверждение снабжено ссылкой на источник из списка в конце. Первоисточники: официальная документация, спецификации, исходный код. Вторичные источники (баг-трекеры с комментариями пользователей, блоги, форумы) помечены как **вторичный**. Где факт подтвердить не удалось, написано **не проверено**.

## Резюме

1. **Web Push на iOS** работает с iOS/iPadOS 16.4 и только у веб-приложения, добавленного на экран «Домой». Разрешение запрашивается по жесту пользователя, членство в Apple Developer Program не нужно [[1]](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/). С iOS 26 любой сайт, добавленный на экран «Домой», по умолчанию открывается как веб-приложение, а требований к «устанавливаемости» в Safari больше нет [[5]](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/).
2. **Геолокация** доступна через Geolocation API, но только в secure context (HTTPS) и после явного разрешения пользователя [[9]](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API). В Chrome 144 появился декларативный элемент `<geolocation>` [[10]](https://developer.chrome.com/blog/geolocation-html-element).
3. **Вход через Telegram в PWA** теперь устроен как стандартный OpenID Connect (Authorization Code + PKCE, `oauth.telegram.org`). Client ID и Client Secret выдаёт @BotFather, телефон запрашивается отдельным scope и только с согласия пользователя [[13]](https://core.telegram.org/bots/telegram-login). Документация старого виджета с HMAC-подписью перенесена в архив, дата отключения не названа [[14]](https://core.telegram.org/widgets/login-legacy).
4. **Карта.** MapLibre GL JS (v6, BSD-3), Leaflet (стабильная 1.9.4, 2.0 в бете, BSD-2) и OpenLayers (v10, BSD-2) открыты, бесплатны и умеют кластеризацию и полигоны. Платные у них только тайлы [[27]](https://github.com/maplibre/maplibre-gl-js/releases/tag/v6.0.0) [[28]](https://registry.npmjs.org/) [[30]](https://openlayers.org/en/latest/apidoc/module-ol_source_Cluster-Cluster.html). Yandex Maps JS API v3 и 2GIS MapGL требуют ключ и тарифицируются в рублях [[36]](https://yandex.ru/maps-api/products/js-api) [[41]](https://docs.2gis.com/en/platform-manager/subscription/pricing).
5. **Спутник и гибрид (v2).** В Yandex JS API v3 спутникового слоя нет [[39]](https://yandex.ru/maps-api/docs/js-api/reference-guide/upgrade.html). В документации 2GIS MapGL спутник не упоминается [[40]](https://docs.2gis.com/en/mapgl/overview/features). У MapTiler есть стиль «Satellite» (hybrid) [[32]](https://www.maptiler.com/cloud/pricing/). Бесплатных спутниковых тайлов без ключа среди изученных источников нет.
6. **Тайлы OSM.** Серверы `tile.openstreetmap.org` работают без SLA, запрещают офлайн и предзагрузку, а коммерческому сервису доступ могут закрыть в любой момент [[31]](https://operations.osmfoundation.org/policies/tiles/). Альтернативы: OpenFreeMap (бесплатно, без ключа, коммерческое использование разрешено, без SLA) [[34]](https://openfreemap.org/) или собственный PMTiles-файл Protomaps на статическом хостинге [[33]](https://docs.protomaps.com/).
7. **Фронтенд.** Общая основа для любого фреймворка: Vite 8 + `vite-plugin-pwa` 2.0 (Workbox) или Serwist [[28]](https://registry.npmjs.org/) [[43]](https://vite-pwa-org.netlify.app/guide/). Обёртки над MapLibre есть для React, Vue и Svelte. У `react-leaflet` лицензия Hippocratic-2.1, она не входит в число OSI-лицензий [[28]](https://registry.npmjs.org/).
8. **Q-05, iOS.** При выборе фото из медиатеки WebKit с iOS 16.4 вырезает GPS. С iOS 17 сохранять ли геометку, решает сам пользователь в меню «Параметры» системного пикера [[18]](https://bugs.webkit.org/show_bug.cgi?id=257534). При съёмке через `<input capture>` GPS вырезается всегда, баг открыт с 2023 года [[19]](https://bugs.webkit.org/show_bug.cgi?id=263192).
9. **Q-05, Android.** Начиная с Android 10 система скрывает геоданные фото от приложения без разрешения `ACCESS_MEDIA_LOCATION` [[21]](https://developer.android.com/training/data-storage/shared/media). Chrome это разрешение не объявляет, а на Android 13+ для `accept="image/*"` открывает системный Photo Picker [[23]](https://chromium.googlesource.com/chromium/src/+/main/ui/android/java/src/org/chromium/ui/base/SelectFileDialog.java) [[24]](https://chromium.googlesource.com/chromium/src/+/main/chrome/android/java/AndroidManifest.xml). По вторичным источникам, в 2026 году геометка теряется на всех путях загрузки из браузера, включая установленную PWA [[25]](https://shkspr.mobi/blog/2026/04/android-now-stops-you-sharing-your-location-in-photos/).
10. **Россия** (допущение об аудитории, не факт). Отечественные провайдеры (Яндекс, 2ГИС) предъявляют требования к ключу и условиям использования. Доступность из России иностранных сервисов (MapTiler, Esri, push-сервис Chrome, Telegram) по первоисточникам **не проверена**.

## Рамки

Сравнение с **Telegram Mini App** отложено по решению пользователя. Вариант вернётся в рассмотрение, если PWA не подойдёт. Факты по Mini App в этот документ не включены. **Native iOS/Android** в прототипы v0 не входит (`docs/architecture.md`) и здесь не исследуется.

Backend (Java + Spring + PostGIS, REST) вне рамок задачи. Он упоминается только там, где от него зависит клиент, например при проверке токенов входа.

## 1. PWA по функциям MobileApp

### Карта (US-1)

Интерактивная карта в PWA — обычная веб-страница с JS-библиотекой карт, у PWA нет собственных ограничений на этот счёт. Выбор библиотеки и тайлов разобран в разделе 2. Особенности:

- MapLibre GL JS 6 требует WebGL2: поддержку WebGL1 из неё убрали [[27]](https://github.com/maplibre/maplibre-gl-js/releases/tag/v6.0.0). Ошибку отсутствия WebGL теперь можно поймать через `map.on("error")`, там же.
- Fullscreen API: в Safari 16.4 он поддерживается без префикса на macOS и iPadOS [[2]](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/). Про iPhone источник не говорит.

### Геолокация (Geo)

| Аспект | Факт | Источник |
| --- | --- | --- |
| Доступность | Baseline «Widely available» с 2015 года, только в secure context (HTTPS) | [[9]](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) |
| Разрешение | Запрос при первом `getCurrentPosition()` или `watchPosition()`. Сколько живёт выданное разрешение, определяет браузер (время, сессия, навсегда). Состояние можно прочитать через Permissions API | [[9]](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) |
| iframe | Permissions-Policy `geolocation`, по умолчанию `self` | [[9]](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) |
| `<geolocation>` | Декларативный элемент с событием `onlocation`, Chrome 144 и выше. Другие браузеры видят в нём `HTMLUnknownElement`, на npm есть полифил | [[10]](https://developer.chrome.com/blog/geolocation-html-element) |
| macOS web app | Веб-приложения из Dock (Safari 17) запрашивают геолокацию через системный диалог | [[6]](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/) |
| iOS, экран «Домой» | Как ведёт себя разрешение в standalone-режиме, первоисточник не описывает. На форумах Apple жалуются на повторный запрос и на то, что запрос не появляется (**вторичный**, не проверено) | — |

### Авторизация (US-2.1, Q-16)

Для PWA рассмотрены варианты из `docs/architecture.md`: local, OAuth2 и tgauth. Вход через Telegram здесь означает вход на сайт, а не Mini App.

| Вариант | Как устроен | Источник |
| --- | --- | --- |
| local (email + пароль) | Реализуется на Backend; SMTP для писем там уже кандидат. В рамках этой задачи не исследовался | — |
| Telegram Login (OIDC) | Authorization Code Flow + PKCE (S256). Endpoints: `https://oauth.telegram.org/auth`, `/token`, JWKS `/.well-known/jwks.json`, discovery `/.well-known/openid-configuration`. В @BotFather (Login Widget) регистрируются Allowed URLs, оттуда же берутся Client ID и Client Secret. Scopes: `openid` (обязателен), `profile`, `phone` (только с согласия пользователя), `telegram:bot_access` (разрешает боту писать пользователю). Отдельного UserInfo endpoint нет. ID token подписан RS256 (по умолчанию), его проверяют по JWKS, `iss` и `aud` = Bot ID | [[13]](https://core.telegram.org/bots/telegram-login) |
| Telegram Login, JS-библиотека | `Telegram.Login.init/open/auth` работает через popup и возвращает `id_token`, который проверяют на сервере. Заголовок `Cross-Origin-Opener-Policy: same-origin` ломает popup: нужен `same-origin-allow-popups` | [[13]](https://core.telegram.org/bots/telegram-login) |
| Telegram Login, legacy-виджет | iframe-виджет: поля `id`, `first_name`, `username`, `photo_url`, `auth_date`, `hash`. Проверка: HMAC-SHA256 от data-check-string с ключом SHA256(bot_token). Документация в архиве, явной даты отключения нет | [[14]](https://core.telegram.org/widgets/login-legacy) |
| Яндекс ID | OAuth 2.0. После регистрации приложения через API можно получить логин, имя, email, телефон и портрет. Есть «мгновенная авторизация» для сайтов; детали веб-SDK не проверены | [[15]](https://yandex.ru/dev/id/doc/ru/) |
| VK ID | Веб-SDK `@vkid/sdk`, OAuth 2.1 с PKCE. Сведения только из вторичных источников, официальная документация (домен `id.vk.ru`) **не проверена** | [[16]](https://www.npmjs.com/package/@vkid/sdk) |

Наблюдение для Q-16: Telegram Login в новой версии — такой же OIDC-провайдер, как остальные. Варианты OAuth2 и tgauth на Backend сводятся к одному механизму. Вывод сделан из того, что у Telegram стандартный OIDC [[13]](https://core.telegram.org/bots/telegram-login); совместимость со Spring Security **не проверена**.

### Push (Q-03)

| Платформа | Факт | Источник |
| --- | --- | --- |
| Общее | Нужен активный service worker, подписка через `PushManager.subscribe()`, сообщение приходит в событие `push`. Endpoint подписки — секретный capability URL | [[8]](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) |
| iOS/iPadOS 16.4+ | Только у веб-приложения на экране «Домой». Запрос разрешения по жесту пользователя. Push идёт через APNs (`*.push.apple.com`), Apple Developer Program не нужен. Badging API доступен | [[1]](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/) [[2]](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/) |
| iOS/iPadOS 18.4+ | Declarative Web Push для веб-приложений на экране «Домой»: уведомление описывается JSON-ом (`web_push: 8030`, `notification.title`, `navigate`), service worker не обязателен. Совместим с обычным Web Push | [[3]](https://webkit.org/blog/16535/meet-declarative-web-push/) [[4]](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/) |
| iOS 26 | Любой сайт, добавленный на экран «Домой», по умолчанию открывается как веб-приложение (переключатель «Open as Web App»), манифест не обязателен | [[5]](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/) |
| macOS (Safari 17+) | Веб-приложения в Dock поддерживают Web Push, badging и service workers | [[6]](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/) |
| Android (Chrome, Firefox) | Push API поддерживается, установка не нужна. Firefox ограничивает квоту «тихих» push, Chrome не ограничивает | [[8]](https://developer.mozilla.org/en-US/docs/Web/API/Push_API) |
| Push-сервис Chrome | Что Chrome доставляет push через FCM (Google), в первоисточнике **не проверено**; работает ли FCM из России, тоже **не проверено** | — |
| Яндекс Браузер | Поддержка установки PWA и Web Push в официальной справке **не найдена** | — |

Вывод: на iOS push в PWA получат только Рыбаки, которые добавили приложение на экран «Домой». Сценарий установки придётся объяснять в интерфейсе, если на Q-03 ответят «да».

### Установка, офлайн, desktop

- **Критерии установки в Chrome**: HTTPS; манифест с `name` или `short_name`, иконками 192 и 512 px, `start_url` и `display` (fullscreen, standalone, minimal-ui или window-controls-overlay); пользователь кликнул по странице и провёл на ней не меньше 30 секунд [[11]](https://web.dev/articles/install-criteria). Service worker в критериях на этой странице не упомянут.
- **iOS**: с 16.4 добавлять на экран «Домой» умеют и сторонние браузеры [[2]](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/), а с iOS 26 у установки нет требований [[5]](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/). Квота хранилища считается от размера диска, `navigator.storage.persist()` защищает от вытеснения [[6]](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/).
- **Вытеснение данных в Safari**: всё хранилище, которое пишет скрипт (IndexedDB, LocalStorage, Cache и регистрации service worker), удаляется после 7 дней использования Safari без взаимодействия с сайтом. У веб-приложений на экране «Домой» свой счётчик, и их данные удаляться не должны [[7]](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/).
- **Офлайн**: service worker кэширует оболочку приложения. Кэшировать тайлы ограничивают условия провайдера: OSM запрещает офлайн и предзагрузку [[31]](https://operations.osmfoundation.org/policies/tiles/), Яндекс запрещает сохранять данные, полученные через API [[38]](https://yandex.ru/dev/commercial/doc/ru/), OpenFreeMap разрешает офлайн-выгрузки с лимитами (3000 тайлов или 50 МБ за раз) [[34]](https://openfreemap.org/). Самостоятельно размещённые тайлы таких ограничений не имеют [[33]](https://docs.protomaps.com/).
- **Desktop**: в Chrome и Edge PWA устанавливается по критериям выше [[11]](https://web.dev/articles/install-criteria). Safari 17 на macOS Sonoma ставит любой сайт в Dock, без манифеста [[6]](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/). Firefox 143 (сентябрь 2025) закрепляет сайт как веб-приложение на панели задач, только на Windows [[12]](https://www.firefox.com/en-US/firefox/143.0/releasenotes/). Без установки PWA остаётся обычным сайтом, так что доступ с desktop есть в любом случае.

## 2. Библиотеки карт

### Сравнение библиотек

Версии взяты из npm registry на 2026-12-08 [[28]](https://registry.npmjs.org/).

| | MapLibre GL JS | Leaflet | OpenLayers | Yandex Maps JS API v3 | 2GIS MapGL |
| --- | --- | --- | --- | --- | --- |
| Версия | 6.21.0; v6 вышла 2026-07-22 [[27]](https://github.com/maplibre/maplibre-gl-js/releases/tag/v6.0.0) | 1.9.4 (2023), 2.0.0-beta.6 (2026-12-03) | 10.11.0 | загружается с серверов Яндекса; на npm только типы | 1.83.0 (загрузчик); SDK грузится с серверов 2GIS |
| Лицензия | BSD-3-Clause | BSD-2-Clause | BSD-2-Clause | условия Яндекса; на npm-пакеты Apache-2.0 | условия 2GIS; загрузчик под BSD-2-Clause |
| Рендеринг | WebGL2, векторные тайлы | DOM/Canvas, растровые тайлы; вектор через плагины | Canvas/WebGL, растр и вектор | векторная схема | WebGL, вектор |
| Кластеризация | встроена в GeoJSON-источник (`cluster`, `clusterMaxZoom`, `clusterRadius`) [[26]](https://maplibre.org/maplibre-gl-js/docs/examples/create-and-style-clusters/) | плагин `leaflet.markercluster` 2.0.0, совместим с 1.9 и 2.0 | `ol/source/Cluster` (`distance`, `minDistance`) [[30]](https://openlayers.org/en/latest/apidoc/module-ol_source_Cluster-Cluster.html) | не встроена, нужен пакет `@yandex/ymaps3-clusterer` [[39]](https://yandex.ru/maps-api/docs/js-api/reference-guide/upgrade.html) | есть, плагин `@2gis/mapgl-clusterer` [[40]](https://docs.2gis.com/en/mapgl/overview/features) |
| Полигоны (Зоны топа, v3) | fill-слои из GeoJSON | `L.Polygon`, GeoJSON | векторные слои | разметка зон, загрузка GeoJSON [[36]](https://yandex.ru/maps-api/products/js-api) | полигоны, GeoJSON-источник [[40]](https://docs.2gis.com/en/mapgl/overview/features) |
| Спутник и гибрид (v2) | через сторонний источник тайлов | через сторонний источник тайлов | через сторонний источник тайлов | **нет** спутникового слоя, можно подключить свой по URL [[39]](https://yandex.ru/maps-api/docs/js-api/reference-guide/upgrade.html) | в документации не упоминается [[40]](https://docs.2gis.com/en/mapgl/overview/features) |
| Ключ и цена | библиотека бесплатна, платят за тайлы | то же | то же | см. ниже | см. ниже |

Замечания:

- MapLibre 6 распространяется только как ESM, сборщику нужна настройка worker [[27]](https://github.com/maplibre/maplibre-gl-js/releases/tag/v6.0.0) [[44]](https://visgl.github.io/react-map-gl/docs/get-started). Ветка 5.x поддерживается параллельно, последняя версия 5.24.1 вышла 2026-11-11 [[28]](https://registry.npmjs.org/).
- Leaflet 2.0 уходит от глобального `L` к ESM и требует браузер не старше Baseline 2022 (Safari 15.4+). Стабильного релиза 2.0 на 2026-12-08 нет [[29]](https://leafletjs.com/2025/05/18/leaflet-2.0.0-alpha.html) [[28]](https://registry.npmjs.org/).
- В Yandex JS API v2.1 есть встроенный кластеризатор и спутниковые типы карты, но поддерживается ли эта версия и на каких условиях, **не проверено**.

### Yandex Maps JS API: условия

- Бесплатно до **500 запросов в сутки** при соблюдении условий бесплатного использования. Стандартная лицензия стоит 195 000 ₽ в год, сверх лимита 390 ₽ за 500 запросов. Тариф «Базовый» (отключение рекламы на одном домене) стоит 2 000 ₽ в месяц [[36]](https://yandex.ru/maps-api/products/js-api).
- В новости о тарификации (ключи, активные на 20.04.2025) приведены другие лимиты: Геокодер 1000 в сутки, Панорамы 100, маршрутизация, геосаджест и поиск по организациям по 1000. Отдельного лимита на загрузку карты там нет [[37]](https://yandex.ru/maps-api/docs/news/new-billing/free-usage.html). **Цифры в двух официальных источниках расходятся.** Что считается «запросом» в JS API, на страницах не определено.
- Условия бесплатного использования: сайт или приложение должны быть общедоступны, регистрация открыта всем; перепродажа запрещена; данные, полученные через API, нельзя сохранять; копирайты и кнопку «Открыть в Картах» нельзя скрывать. При регулярном превышении лимита доступ блокируется «без права восстановления» [[38]](https://yandex.ru/dev/commercial/doc/ru/).

### 2GIS MapGL: условия

- Нужен ключ. Демо-ключ бесплатный и выдаётся в Platform Manager. Его лимит: 500 000 запросов Map Tiles API **всего**, срок действия не указан [[41]](https://docs.2gis.com/en/platform-manager/subscription/pricing).
- Тарифицируются запросы тайлов, а не загрузки карты: один запрос — один векторный тайл 256×256. Карта 800×600 загружает от 12 до 30 тайлов [[42]](https://docs.2gis.com/en/mapgl/overview/tariffs).
- Цена: 100 000 тайлов в месяц — 8 000 ₽, 1 000 000 — 56 000 ₽. Подписка на Map Tiles API включает безлимитный доступ к MapGL JS API [[41]](https://docs.2gis.com/en/platform-manager/subscription/pricing).
- Бесплатного тарифа, кроме демо-ключа, страница не описывает [[41]](https://docs.2gis.com/en/platform-manager/subscription/pricing).

### Источники тайлов для открытых библиотек

| Источник | Что даёт | Условия | Источник |
| --- | --- | --- | --- |
| `tile.openstreetmap.org` | растровые OSM-тайлы | обязательна атрибуция; нужен уникальный User-Agent или Referer; запрещены офлайн и предзагрузка; нет SLA; коммерческим сервисам доступ могут закрыть в любой момент | [[31]](https://operations.osmfoundation.org/policies/tiles/) |
| OpenFreeMap | векторные OSM-тайлы для MapLibre (стили Positron, Bright, Liberty и др.) | бесплатно, без регистрации и ключей, коммерческое использование разрешено, нет SLA, проект живёт на пожертвования; можно развернуть у себя (PMTiles) | [[34]](https://openfreemap.org/) |
| Protomaps (PMTiles) | один файл с OSM-базовой картой, читается HTTP Range-запросами, работает с MapLibre, Leaflet и OpenLayers | хостится самостоятельно (S3 или любой сервер); лицензии BSD и ODbL | [[33]](https://docs.protomaps.com/) |
| MapTiler Cloud | векторные стили, есть «Satellite» (hybrid) | Free: 5 000 map sessions и 100 000 API-запросов в месяц, только для тестов, PoC и некоммерческого использования; при превышении сервис останавливается до конца месяца; логотип MapTiler обязателен. Flex — $30 в месяц | [[32]](https://www.maptiler.com/cloud/pricing/) |
| Esri (ArcGIS Location Platform) | базовые карты, в том числе спутниковые снимки | 2 млн тайлов в месяц бесплатно, дальше $0.15 за 1000 тайлов. Данные из поисковой выдачи, страницу цен открыть не удалось (**не проверено**) | [[35]](https://www.esri.com/en-us/arcgis/products/arcgis-location-platform/services/basemaps-mapping) |

Доступность MapTiler и Esri из России и для российских пользователей в источниках не упоминается, это **не проверено**.

## 3. Фронтенд-стек

Версии взяты из npm registry на 2026-12-08 [[28]](https://registry.npmjs.org/).

| Слой | Варианты | Комментарий |
| --- | --- | --- |
| Сборщик | Vite 8.4 (Rolldown внутри, Node ^20.19 или ≥22.12) | общий для всех фреймворков ниже |
| PWA-плагин | `vite-plugin-pwa` 2.0.0 (Workbox 7.4, генерирует манифест и service worker в режимах `generateSW` или `injectManifest`) [[43]](https://vite-pwa-org.netlify.app/guide/); Serwist 9.6 (`@serwist/vite`) | у `vite-plugin-pwa` есть гайды для React, Vue, Svelte/SvelteKit, Solid, Preact, Nuxt, Astro и других [[43]](https://vite-pwa-org.netlify.app/guide/) |
| Фреймворк | React 19.3, Vue 3.5, Svelte 5.60 / SvelteKit 3.5, Solid 2.0, Angular 22 | для карты с точками и формы Рыбалки годится любой |
| Обёртка MapLibre | React: `react-map-gl` 8.1 (импорт `react-map-gl/maplibre`, MIT) [[44]](https://visgl.github.io/react-map-gl/docs/get-started); Vue: `@indoorequal/vue-maplibre-gl` 9.0 (MIT, maplibre ^6); Svelte: `svelte-maplibre-gl` 2.3 (поддерживает maplibre-gl только до 6.19) | версии MapLibre, поддерживаемые обёрткой, надо сверять с её peerDependencies |
| Обёртка Leaflet | React: `react-leaflet` 5.0 (peer `leaflet ^1.9`, лицензия **Hippocratic-2.1**); Vue: `@vue-leaflet/vue-leaflet` 0.10.1 (последний релиз 2023) | Hippocratic — не OSI-лицензия, её стоит согласовать |
| Чтение EXIF (для Q-05) | `exifr` 7.1.3 (MIT, последний релиз 2021) | только если геоданные понадобятся |

Telegram Mini App отложен, поэтому вопрос общей кодовой базы PWA и Mini App здесь не рассматривается.

## 4. Q-05: геоданные Фото улова в браузере

Здесь только факты. Продуктовую часть Q-05 решают в `grilling`.

### iOS (Safari и все браузеры на WebKit)

| Путь | Что происходит с EXIF GPS | Источник |
| --- | --- | --- |
| `<input type="file">`, выбор из медиатеки, iOS 16.4–16.x | GPS вырезается, остальной EXIF сохраняется | [[18]](https://bugs.webkit.org/show_bug.cgi?id=257534) |
| То же, iOS 17+ | В системном пикере есть меню «Параметры», где пользователь решает, передавать ли геопозицию. По умолчанию, видимо, не передаёт: **не проверено**. Сотрудник WebKit сослался на WWDC23. Баг закрыт как CONFIGURATION CHANGED | [[18]](https://bugs.webkit.org/show_bug.cgi?id=257534) |
| То же, практика | Пользователь форума сообщает, что на iPadOS 17.4.1 и 18.3 GPS сохранялся (**вторичный**, ответа Apple нет) | [[20]](https://developer.apple.com/forums/thread/773990) |
| `<input type="file" capture>`, съёмка камерой ([[17]](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture)) | GPS вырезается всегда: меню «Параметры» действует только для готовых фото из медиатеки. Сотрудник WebKit пишет, что при конвертации в JPEG EXIF удаляется, и чтобы перестать удалять геоданные, нужно меню параметров для камеры. Баг REOPENED, последняя активность в 2023-10 | [[19]](https://bugs.webkit.org/show_bug.cgi?id=263192) |
| Веб-приложение на экране «Домой» | Отличий от Safari в источниках не нашлось, **не проверено** | — |

### Android (Chrome)

| Факт | Источник |
| --- | --- |
| Начиная с Android 10 (scoped storage) система по умолчанию скрывает геоданные фото. Чтобы получить EXIF без вырезания, приложение объявляет `ACCESS_MEDIA_LOCATION`, получает согласие пользователя во время работы и читает оригинал через `MediaStore.setRequireOriginal()` | [[21]](https://developer.android.com/training/data-storage/shared/media) |
| В манифесте Chrome (`chrome/android/java/AndroidManifest.xml`, ветка main) разрешения `ACCESS_MEDIA_LOCATION` нет. Есть `CAMERA`, `READ_EXTERNAL_STORAGE`, `ACCESS_FINE_LOCATION` | [[24]](https://chromium.googlesource.com/chromium/src/+/main/chrome/android/java/AndroidManifest.xml) |
| Chrome открывает фото-пикер, если все типы в `accept` — `image/*` (или `video/*`) и нет `capture`. На Android 13+ (`TIRAMISU`) это системный Android Media Picker (`ACTION_GET_CONTENT` или `ACTION_PICK_IMAGES`), ниже — собственный пикер Chrome. Если в `accept` есть не медиатипы или `accept` пуст, открывается обычный выбор файлов | [[23]](https://chromium.googlesource.com/chromium/src/+/main/ui/android/java/src/org/chromium/ui/base/SelectFileDialog.java) |
| С `capture` Chrome запускает `MediaStore.ACTION_IMAGE_CAPTURE` с `EXTRA_OUTPUT` на свой URI, то есть файл пишет приложение камеры. Пишет ли камера GPS в этот файл, зависит от приложения камеры и его настроек: **не проверено** | [[23]](https://chromium.googlesource.com/chromium/src/+/main/ui/android/java/src/org/chromium/ui/base/SelectFileDialog.java) |
| Системный Photo Picker есть на Android 11+ (на более старых версиях — бэкпорт). Удаляет ли он геоданные, его документация не говорит | [[22]](https://developer.android.com/training/data-storage/shared/photopicker) |
| В апреле 2026 автор OpenBenches сообщил, что геометка теряется при загрузке через `accept="image/jpeg"` (фото-пикер), позже и через обычный `<input type="file">` (файловый менеджер), а также в PWA. Сохраняет её только копирование по USB на компьютер. Версии Android и Chrome он не указал. Ссылается на Google Issue Tracker 243294058, 428397711 и 485307531 (**вторичный**, трекер не открывал) | [[25]](https://shkspr.mobi/blog/2026/04/android-now-stops-you-sharing-your-location-in-photos/) |

Вывод по первоисточникам такой. Сам Chrome GPS не вырезает, но у него нет разрешения, без которого Android 10+ отдаёт фото с вырезанными геоданными. Это вывод из сочетания [[21]](https://developer.android.com/training/data-storage/shared/media) и [[24]](https://chromium.googlesource.com/chromium/src/+/main/chrome/android/java/AndroidManifest.xml); прямого заявления Google нет.

### Альтернатива: геолокация устройства

- Координаты устройства можно запросить через Geolocation API или элемент `<geolocation>` в момент выбора или загрузки фото [[9]](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) [[10]](https://developer.chrome.com/blog/geolocation-html-element). Это место загрузки, а не место съёмки. Совпадают они только тогда, когда Рыбак фотографирует и загружает в одном месте.
- Ошибка WebKit 257534 как раз об этом: сотрудник WebKit объясняет, что разрешение сайта на геолокацию не считается согласием на передачу геометки фото, потому что место на фото может отличаться от текущего [[18]](https://bugs.webkit.org/show_bug.cgi?id=257534).

## Что проверить в прототипах (#3)

1. Карта MapLibre 6 с синтетическими точками (US-1.3): сколько точек держит встроенная кластеризация на средних телефонах iOS и Android, сколько весит бандл.
2. Тот же экран на Leaflet 1.9 + `leaflet.markercluster` для сравнения, если нужен растровый вариант.
3. Тайлы: OpenFreeMap и собственный PMTiles против Yandex JS API v3. Важно, как каждый вариант открывается из России (допущение об аудитории).
4. Спутник для v2: какой провайдер доступен и по какой цене (MapTiler или Esri, их доступность из России); подключается ли сторонний спутниковый слой к Yandex v3.
5. Установка на iPhone (iOS 26) и Android, затем тестовый Web Push. Отдельно проверить, работает ли push в Яндекс Браузере.
6. Геолокация в standalone-режиме на iOS: повторяются ли запросы разрешения.
7. Q-05 на реальных устройствах: `<input type="file" accept="image/*">`, тот же input с `capture="environment"`, вариант с не медиатипом в `accept` (обычный выбор файлов на Android), всё в Safari, Chrome и установленной PWA. Читать EXIF через `exifr` и записывать, остался ли GPS.
8. Вход через Telegram OIDC на тестовой странице: popup или redirect, заголовок COOP, что приходит в `id_token`.

Ниже то, что подсказал разбор ГдеБЕНЗ (`docs/research/gdebenz-reference.md`):

9. Запасной вариант карты: MapLibre как основной движок и переход на Leaflet с растром, если нет WebGL или не загрузились векторные тайлы. Стоит ли второй движок своей сложности?
10. Офлайн (Q-20): service worker кэширует оболочку и тайлы с лимитом в байтах; у сетевых запросов есть таймаут. Проверить в режиме полёта и на «висящей» сети.
11. Встроенные браузеры Telegram и VK: работает ли там геолокация; подсказка «открыть в браузере».
12. Сценарий установки: своя кнопка через `beforeinstallprompt` на Android и desktop, инструкция на iOS; состояния подписки на push (не установлено на iOS, не выполнен вход, запрещено).

## Вопросы для `/grill-with-docs`

1. Q-03: нужны ли push в v1–v3? Если да, допустимо ли, что на iOS их получат только Рыбаки, установившие приложение на экран «Домой»?
2. Q-05: если геометку Фото улова в браузере получить почти нельзя, достаточно ли геопозиции устройства в момент загрузки? Или Рыбак сам ставит точку на карте?
3. Q-16: какие провайдеры входа нужны: Telegram (OIDC), Яндекс ID, VK ID, local? Нужен ли телефон Рыбака?
4. Аудитория: правда ли основная аудитория в России? От этого зависят провайдер карт и спутника и выбор между Яндексом/2ГИС и OSM-стеком.
5. Q-20: нужен ли офлайн-режим карты (рыбалка за городом)? От ответа зависит, можно ли брать OSM-тайлы, Яндекс или нужен собственный PMTiles.
6. Бюджет на карты: готовы ли платить за тайлы и спутник (MapTiler Flex от $30 в месяц, 2ГИС от 8 000 ₽ в месяц, лицензия Яндекса 195 000 ₽ в год) или нужен только бесплатный вариант?
7. Нужен ли desktop как полноценная платформа или достаточно сайта в браузере?

## Источники

Первоисточники, если не указано иное. Все проверены 2026-12-08.

1. WebKit. [Web Push for Web Apps on iOS and iPadOS](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/), 2023-02-16.
2. WebKit. [WebKit Features in Safari 16.4](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/).
3. WebKit. [Meet Declarative Web Push](https://webkit.org/blog/16535/meet-declarative-web-push/), 2025-03-27.
4. WebKit. [WebKit Features in Safari 18.4](https://webkit.org/blog/16574/webkit-features-in-safari-18-4/).
5. WebKit. [WebKit Features in Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/).
6. WebKit. [WebKit Features in Safari 17.0](https://webkit.org/blog/14445/webkit-features-in-safari-17-0/).
7. WebKit. [Full Third-Party Cookie Blocking and More](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/), 2020.
8. MDN. [Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API).
9. MDN. [Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API).
10. Chrome for Developers. [Introducing the `<geolocation>` HTML element](https://developer.chrome.com/blog/geolocation-html-element), 2026-01-13.
11. web.dev. [What does it take to be installable?](https://web.dev/articles/install-criteria)
12. Mozilla. [Firefox 143.0 Release Notes](https://www.firefox.com/en-US/firefox/143.0/releasenotes/), 2025-09.
13. Telegram. [Log In With Telegram](https://core.telegram.org/bots/telegram-login) (OIDC).
14. Telegram. [Telegram Login Widget (legacy)](https://core.telegram.org/widgets/login-legacy).
15. Яндекс. [Яндекс ID для разработчиков](https://yandex.ru/dev/id/doc/ru/).
16. npm. [@vkid/sdk](https://www.npmjs.com/package/@vkid/sdk). **Вторичный**: сведения о VK ID получены через поиск, официальная документация не открывалась.
17. MDN. [HTML attribute: capture](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Attributes/capture).
18. WebKit Bugzilla. [Bug 257534: Uploading photos on iOS strips Exif GPS location data](https://bugs.webkit.org/show_bug.cgi?id=257534). Комментарии сотрудников WebKit.
19. WebKit Bugzilla. [Bug 263192: Uploading from camera on iOS unconditionally strips EXIF GPS location data](https://bugs.webkit.org/show_bug.cgi?id=263192). Комментарии сотрудников WebKit.
20. Apple Developer Forums. [Thread 773990](https://developer.apple.com/forums/thread/773990), 2025-02. **Вторичный**.
21. Android Developers. [Access media files from shared storage](https://developer.android.com/training/data-storage/shared/media), разделы о `ACCESS_MEDIA_LOCATION`.
22. Android Developers. [Photo picker](https://developer.android.com/training/data-storage/shared/photopicker).
23. Chromium. [`ui/android/.../SelectFileDialog.java`](https://chromium.googlesource.com/chromium/src/+/main/ui/android/java/src/org/chromium/ui/base/SelectFileDialog.java), ветка main на 2026-12-08.
24. Chromium. [`chrome/android/java/AndroidManifest.xml`](https://chromium.googlesource.com/chromium/src/+/main/chrome/android/java/AndroidManifest.xml), ветка main на 2026-12-08.
25. Terence Eden. [Android now stops you sharing your location in photos](https://shkspr.mobi/blog/2026/04/android-now-stops-you-sharing-your-location-in-photos/), 2026-04-13. **Вторичный**.
26. MapLibre. [Create and style clusters](https://maplibre.org/maplibre-gl-js/docs/examples/create-and-style-clusters/).
27. MapLibre. [maplibre-gl-js v6.0.0 release notes](https://github.com/maplibre/maplibre-gl-js/releases/tag/v6.0.0), 2026-07-22.
28. [npm registry](https://registry.npmjs.org/): версии, даты и лицензии пакетов на 2026-12-08.
29. Leaflet. [Leaflet 2.0.0 alpha](https://leafletjs.com/2025/05/18/leaflet-2.0.0-alpha.html), 2025-05-18; [leafletjs.com](https://leafletjs.com/).
30. OpenLayers. [`ol/source/Cluster`](https://openlayers.org/en/latest/apidoc/module-ol_source_Cluster-Cluster.html), v10.11.0.
31. OSMF. [Tile Usage Policy](https://operations.osmfoundation.org/policies/tiles/).
32. MapTiler. [Cloud pricing](https://www.maptiler.com/cloud/pricing/).
33. Protomaps. [Documentation](https://docs.protomaps.com/).
34. [OpenFreeMap](https://openfreemap.org/).
35. Esri. [ArcGIS Location Platform: Basemaps and Mapping](https://www.esri.com/en-us/arcgis/products/arcgis-location-platform/services/basemaps-mapping). **Не проверено**: цифры взяты из поисковой выдачи.
36. Яндекс. [JavaScript API — карты на сайт](https://yandex.ru/maps-api/products/js-api).
37. Яндекс. [Изменения в тарификации API Яндекс Карт для бесплатного использования](https://yandex.ru/maps-api/docs/news/new-billing/free-usage.html).
38. Яндекс. [Условия бесплатного использования API Яндекс Карт](https://yandex.ru/dev/commercial/doc/ru/).
39. Яндекс. [Руководство по переходу на JS API v3](https://yandex.ru/maps-api/docs/js-api/reference-guide/upgrade.html).
40. 2GIS. [MapGL JS API: features](https://docs.2gis.com/en/mapgl/overview/features).
41. 2GIS. [Pricing and limits](https://docs.2gis.com/en/platform-manager/subscription/pricing).
42. 2GIS. [MapGL JS API: tariffs](https://docs.2gis.com/en/mapgl/overview/tariffs).
43. Vite PWA. [Getting started](https://vite-pwa-org.netlify.app/guide/).
44. vis.gl. [react-map-gl: Get started](https://visgl.github.io/react-map-gl/docs/get-started).
