# vaas1k Morphe Patches

Единый бандл патчей Morphe от vaas1k. Объединяет и заменяет прежние отдельные репозитории:
- `vaas1k/morphe-patches-youtube`
- `vaas1k/morphe-patches-vk-video`
- `vaas1k/VK-Zen`

## Подключение в Morphe Manager

URL источника патчей:

```text
https://raw.githubusercontent.com/vaas1k/morphe-patches/main/patches-bundle.json
```

> **YouTube:** патчи для YouTube работают как аддон поверх официального бандла [`MorpheApp/morphe-patches`](https://github.com/MorpheApp/morphe-patches) — подключайте оба источника.

## Поддерживаемые приложения

| Приложение | Пакет | Основные возможности |
| :--- | :--- | :--- |
| YouTube (add-on) | `com.google.android.youtube` | Gemini Ask (кнопка в плеере), Expand Read More (раскрытие описаний и комментариев) |
| VK Видео | `com.vk.vkvideo` | Блокировка рекламы (лента, плеер, баннер), безлимитный фон, выбор качества, Expand Read More, отключение телеметрии, обход VPN-детекта и антитампера, клонирование, цвета иконки |
| VK Видео Android TV | `com.vk.tv` | Блокировка рекламы (прероллы/мидроллы/построллы, Vitrina live, баннер на паузе, snackbar подписки), обход VPN-regex, MyTracker, Tracer, клонирование, перекраска `tv_banner` |
| VK Zen (ВКонтакте) | `com.vkontakte.android` | Блокировка рекламы (лента, клипы, мессенджер, видео, баннеры, аудио), настройка навигации, офлайн-кеш и фоновая музыка, пуши, Expand Read More, качество видео, обход VPN/телеметрии/антитампера, клонирование, цвета иконки |

## Сборка

```bash
./gradlew :patches:buildAndroid :patches:generatePatchesList --no-daemon
```

Готовый бандл создаётся в `patches/build/libs/patches-<version>.mpp`, список патчей обновляется в `patches-list.json`.

<!-- AV_SCAN_START -->
Отчёт антивирусной проверки Jotti появится здесь автоматически после релиза.
<!-- AV_SCAN_END -->
