# Localization Manager

**Перевод модов Minecraft Java на вашем компьютере: бесплатно и без интернета.**

[English](README.md) · [Скачать](https://github.com/BerserkStoPudovo/Localization-Manager/releases/latest) · [Безопасность](SECURITY.md) · [Лицензия](LICENSE)

Перетащите `.jar` мода в окно, выберите языки, нажмите одну кнопку. Нейросеть на вашем компьютере переведёт тексты и соберёт новый файл мода или ресурс-пак. Оригинальный мод не изменяется.

## ⬇️ Скачать версию 3.0.0

Нажмите ссылку для своей системы, и загрузка начнётся.

| Ваша система | Скачать |
|---|---|
| **Windows** 10 / 11 | **[⬇️ Установщик Windows (.exe, 38 МБ)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Windows-Setup.exe)** · [без установки (.zip, 51 МБ)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Windows-portable.zip) |
| **Linux** x86_64, Ubuntu 22.04 или новее | **[⬇️ Linux (.tar.gz, 83 МБ)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-Linux-x86_64.tar.gz)** |
| **macOS** на Apple Silicon (M1 и новее) | **[⬇️ macOS Apple Silicon (.zip, 38 МБ)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-macOS-AppleSilicon.zip)** |
| **macOS** на Intel | **[⬇️ macOS Intel (.zip, 41 МБ)](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/LocalizationManager-3.0.0-macOS-Intel.zip)** |

Зелёная кнопка **Code** и архивы «Source code» программу **не** содержат. [Контрольные суммы](https://github.com/BerserkStoPudovo/Localization-Manager/releases/download/v3.0.0/SHA256SUMS.txt) · [Все версии](https://github.com/BerserkStoPudovo/Localization-Manager/releases)

Сборки не подписаны платным сертификатом, поэтому система предупредит при первом запуске. Сначала сверьте SHA-256 скачанного файла со строкой в `SHA256SUMS.txt`.

## Возможности

- Переводит языковые файлы и стандартные книги Patchouli.
- **20 языков** в любом направлении: английский, китайский (упрощённый), хинди, испанский, арабский, французский, португальский (Бразилия и Португалия), русский, индонезийский, немецкий, японский, вьетнамский, турецкий, тамильский, корейский, украинский, польский, итальянский, нидерландский. Интерфейс переведён на все.
- Локальные модели, включая **Hy-MT3** от Tencent (102 языка; программа предлагает 20 из них, которые есть в Minecraft).
- В расширенном режиме: редактор, глоссарий, память переводов, проверка качества и предложения улучшений. Ручные правки не перезаписываются.

## Установить

### Windows

1. Запустите `LocalizationManager-…-Windows-Setup.exe`. Установка только для вашего пользователя, права администратора не нужны.
2. Если появится SmartScreen: **Подробнее → Выполнить в любом случае**.
3. Откройте **Localization Manager** из меню «Пуск».

Проверка хэша в PowerShell:

```powershell
Get-FileHash .\LocalizationManager-3.0.0-Windows-Setup.exe -Algorithm SHA256
```

Без установки: распакуйте `…-Windows-portable.zip` в папку, куда можно писать, и запустите `Localization Manager.exe`.

### Linux (Ubuntu 22.04 или новее)

```bash
tar -xzf LocalizationManager-*-Linux-x86_64.tar.gz
cd LocalizationManager
./install.sh
```

Если не хватает библиотек:

```bash
sudo apt install libxcb-cursor0 libxkbcommon-x11-0 libegl1 libgl1 libfontconfig1 libdbus-1-3 libvulkan1
```

### macOS

1. Распакуйте архив (для M1 и новее — `AppleSilicon`, для старых Mac — `Intel`) и перетащите приложение в «Программы».
2. Приложение не нотаризовано: откройте его один раз, затем **Системные настройки → Конфиденциальность и безопасность → Всё равно открыть**.

## Первый запуск

1. Нажмите **Установить…** и выберите модель. Она скачивается один раз.
2. Перетащите `.jar` мода в окно.
3. Выберите языки и нажмите **«Перевести и собрать»**.
4. Положите результат в `mods` вместо оригинала (ресурс-пак — в `resourcepacks`).

## Модели

| Модель | Загрузка | Нужно памяти (ОЗУ + видео) | Для чего | Системы |
|---|---|---|---|---|
| Hy-MT3 1.8B | 1,3 ГБ | около 4 ГБ | слабые компьютеры | все |
| **Hy-MT3 7B** (по умолчанию) | 4,8 ГБ | около 8 ГБ | обычный выбор | все |
| Hy-MT3 30B-A3B | 18 ГБ | около 24 ГБ | лучшее качество, медленно | все |
| Hy-MT2 7B | 4,3 ГБ | около 8 ГБ | прошлое поколение | все |
| TranslateGemma 4B / 12B / 27B | 3–17 ГБ | 6–24 ГБ | альтернатива | Windows |

## Ограничения

- Тексты внутри Java-кода, NBT и нестандартных квестов у обычных модов не переводятся. Отдельный адаптер есть только для TBATEC (NeoForge 1.21.1, английский → русский).
- Машинный перевод ошибается, особенно в коротких названиях предметов. Проверяйте результат в игре.
- Это не антивирус. Подробнее о том, что программа защищает и чего не может, — в [SECURITY.md](SECURITY.md).

## Лицензия

Пользоваться и делиться неизменёнными копиями можно всем бесплатно. Изменять программу и распространять изменённые версии нельзя. См. [LICENSE](LICENSE).
