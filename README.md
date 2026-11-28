# Тсс! Коты спят 🐱 (Shh! Cats Asleep)

Уютная головоломка для Android: укладывай пледы, собирай ряды и отправляй котиков спать.

- Игра: `src/game.html` (один файл, Canvas + WebAudio, без библиотек)
- Сборка веб-файла со шрифтами: `python3 tools/build.py` → `www/index.html`
- Android-обёртка: Capacitor 8 (`android/`), реклама: `@capacitor-community/admob`
- Сборка AAB/APK: GitHub Actions (`.github/workflows/android.yml`); готовые файлы появляются в ветке `builds`
- Тексты и графика для Google Play: папка `store/`
- Политика конфиденциальности: [PRIVACY.md](PRIVACY.md)

## Реклама AdMob
Стоят **боевые** ID (с версии 1.1.1): приложение `ca-app-pub-2661743786807698~6339491603`, блоки — в объекте `ADCFG` в `src/game.html`.
Эмуляторы Android автоматически получают тестовую рекламу. На своём телефоне по рекламе не нажимать — добавьте его как тестовое устройство в AdMob.
После публикации в Google Play свяжите приложение в AdMob с его страницей в магазине.

Ключ подписи (`upload keystore`) в репозитории **не хранится**.
