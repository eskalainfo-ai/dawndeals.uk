# Полное руководство по публикации DawnDeals.uk в Google Play Market

Этот архив содержит **весь готовый проект** для облачной сборки подписанного **Android App Bundle (`.aab`)** с `targetSdk 36` (Android 16) и публикации приложения **DawnDeals.uk** в Google Play Console.

---

## Содержимое архива

```text
dawndeals-google-play-kit/
├── package.json                           # Конфигурация Capacitor 7 и плагинов Android
├── capacitor.config.json                  # ID приложения uk.dawndeals.app, тёмная тема и заставка
├── .gitignore                             # Исключение временных файлов и ключей из Git
├── .github/
│   └── workflows/
│       └── build-google-play.yml          # Автоматическая облачная сборка .AAB и .APK в GitHub Actions
├── www/
│   └── index.html                         # Мобильная версия приложения DawnDeals.uk
├── assets/
│   ├── icon.png                           # Иконка 512×512 PNG для Google Play Console
│   ├── icon-only.png                      # Исходник 1024×1024 для генерации адаптивных иконок Android
│   ├── icon.svg                           # Векторный логотип DawnDeals.uk
│   ├── splash.png                         # Заставка (Splash Screen) 1024×1024
│   └── feature_graphic.png                # Баннер 1024×500 PNG (Feature Graphic) для Google Play
├── privacy_policy.html                    # Готовая Политика конфиденциальности (разместите на сайте)
└── GOOGLE_PLAY_GUIDE.md                   # Эта инструкция
```

---

## Шаг 1. Создание ключа подписи (Upload Keystore)

Для Google Play каждый `.aab` должен быть подписан вашим приватным ключом (храните его в надёжном месте и **никогда не загружайте сам `.jks` файл в публичный GitHub**).

Выполните в терминале (Windows PowerShell / Mac / Linux, требуется установленная Java JDK):

```bash
keytool -genkey -v -keystore dawndeals-release.jks -keyalg RSA -keysize 2048 -validity 10000 -alias dawndeals
```

Затем переведите ключ в строку Base64 для GitHub Secrets:
- **Mac / Linux:**
  ```bash
  base64 -i dawndeals-release.jks | pbcopy
  ```
- **Windows (PowerShell):**
  ```powershell
  [Convert]::ToBase64String([IO.File]::ReadAllBytes("dawndeals-release.jks")) | Set-Clipboard
  ```

---

## Шаг 2. Облачная сборка `.AAB` через GitHub Actions (без Android Studio)

1. Создайте новый **приватный** репозиторий на GitHub (например, `dawndeals-android`).
2. Загрузите в корень репозитория **все файлы из распакованного архива** (обязательно сохраните папку `.github/workflows/`).
3. Перейдите в **Settings → Secrets and variables → Actions → New repository secret** и добавьте 4 секрета:
   - `KEYSTORE_BASE64` — строка Base64 из Шага 1
   - `KEYSTORE_PASSWORD` — пароль от keystore
   - `KEY_ALIAS` — `dawndeals`
   - `KEY_PASSWORD` — пароль от ключа (обычно совпадает с паролем keystore)
4. Откройте вкладку **Actions** → выберите **Build DawnDeals.uk Google Play Release (.AAB)** → нажмите **Run workflow**.
5. Через 3–4 минуты в разделе **Artifacts** скачайте готовый файл **`DawnDeals-GooglePlay-AAB`** (`app-release.aab`) и тестовый **`DawnDeals-Test-APK`**.

---

## Шаг 3. Готовые тексты для Google Play Console (Store Listing)

### English (en-GB — основной язык для Великобритании)
- **App name (до 30 символов):** `DawnDeals.uk — UK Grocery Deals`
- **Short description (до 80 символов):** `Compare 16 UK supermarkets, Clubcard offers, live price radar & Smart Split.`
- **Full description:**
  > Save money on your weekly UK grocery shop with **DawnDeals.uk** — your real-time supermarket deals radar and smart basket comparator.
  >
  > **Key Features:**
  > • **16 Major UK Grocery Chains:** Tesco, Sainsbury's, Asda, Aldi, Lidl, Morrisons, Waitrose, Co-op, M&S Food, Iceland, B&M, Home Bargains, Superdrug, Farmfoods, Heron Foods, and Nisa.
  > • **Clubcard & Loyalty Offers:** Quickly filter loyalty discounts including Tesco Clubcard Price, Nectar Price, Lidl Plus, More Card, Co-op Member, and more.
  > • **Smart Basket & Smart Split:** Compare your shopping list across supermarkets to see the single cheapest store or the optimal multi-store split.
  > • **Price Drop Alerts:** Add discounted or regular-price items to your list and get notified when another UK chain offers a cheaper price.
  > • **6 Languages:** English, Polish, Russian, Lithuanian, Latvian, and Romanian.
  > • **Light & Dark Mode:** Comfortable shopping list interface day and night.

### Русский (ru-RU)
- **Название:** `DawnDeals.uk — Скидки UK`
- **Краткое описание:** `Сравнение 16 супермаркетов UK, акции Clubcard, радар скидок и умная корзина.`
- **Полное описание:**
  > Экономьте на покупках в Великобритании с **DawnDeals.uk** — радаром скидок и сравнением цен по 16 продуктовым сетям UK (Tesco, Sainsbury's, Asda, Aldi, Lidl, Morrisons, Waitrose, Co-op, M&S Food, Iceland, B&M, Home Bargains, Superdrug, Farmfoods, Heron Foods, Nisa).
  > Поддержка карт лояльности (Clubcard, Nectar, Lidl Plus), умный поиск товаров со скидкой и без, авто-алерты снижения цен для вашей корзины, режим «Умный сплит», 6 языков и тёмная тема.

---

## Шаг 4. Графика и анкеты Google Play Console

1. **Иконка приложения (512×512):** загрузите `assets/icon.png`.
2. **Картинка для описания (Feature Graphic 1024×500):** загрузите `assets/feature_graphic.png`.
3. **Скриншоты (минимум 2 шт. для телефона):** сделайте 4 скриншота установленного тестового `.apk` (Радар, Сравнение корзины, Алерты, Личный кабинет).
4. **Политика конфиденциальности:** опубликуйте `privacy_policy.html` на вашем сайте (например, `https://dawndeals.uk/privacy`) и вставьте ссылку в **App content → Privacy policy**.
5. **Data Safety (Безопасность данных):**
   - Собирает ли приложение данные? **Нет** (все настройки и списки хранятся локально на устройстве) — либо **Да (Email/Имя, опционально)**, если подключите облачную синхронизацию.
   - Передача данных третьим лицам: **Нет**.
6. **Ads (Реклама):** `No, my app does not contain ads`.
7. **Target Audience (Целевая аудитория):** `18 and over` (упрощает модерацию, не требует семейной политики).
8. **Личный аккаунт разработчика:** Google Play требует провести **14-дневное закрытое тестирование** (Closed Testing) минимум с **12 тестировщиками**, прежде чем откроется кнопка публикации в Production.
