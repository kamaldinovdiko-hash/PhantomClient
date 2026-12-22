# Phantom Client 1.0

Android-клиент для Minecraft Bedrock: интерфейс на Kotlin + Jetpack Compose, заготовка ядра на C++/NDK, связь через JNI.

## Что уже есть

- Принудительная горизонтальная ориентация и полноэкранный режим.
- Чёрно-фиолетовый интерфейс с анимированным энергетическим ядром.
- Главный экран с разделами Client, Visual, Soft, Inventory, World, Configs.
- Настройки, профиль, обновления.
- Кнопка запуска Minecraft Bedrock.
- Локализация RU/EN с переключением в настройках.
- Реестр модулей, рассчитанный на расширение.
- Заготовка C++-ядра и JNI-моста.

## Важно

Игровые модули пока не реализованы. Переключатели в разделах модулей отключены и не влияют на игру. Это сделано специально, чтобы интерфейс не имитировал несуществующие функции.

## Сборка локально

1. Установите Android Studio с JDK 17.
2. Установите Android SDK 34, NDK 26.1.10909125 и CMake 3.22.1.
3. Откройте папку проекта в Android Studio.
4. Дождитесь синхронизации Gradle.
5. Соберите `app` или выполните `gradle assembleDebug`.

APK появится в `app/build/outputs/apk/debug/app-debug.apk`.

## Сборка через GitHub Actions

1. Загрузите проект в репозиторий GitHub.
2. Убедитесь, что файл `.github/workflows/build.yml` добавлен в репозиторий.
3. Откройте вкладку Actions.
4. Выберите workflow `Build Phantom Client APK`.
5. Нажмите `Run workflow`.
6. После сборки скачайте артефакт `PhantomClient-debug`.

## Структура

```
app/src/main/java/com/phantom/client/
  core/          JNI-мост
  localization/  переключение языка
  modules/       реестр модулей
  navigation/    навигация Compose
  ui/components/ ядро, стеклянные карточки, кнопки
  ui/screens/    экраны
  ui/theme/      цвета и типографика
app/src/main/cpp/ заготовка C++-ядра
```

## Добавление модуля

Создайте `PhantomModule` и зарегистрируйте его через `ModuleRegistry.register(...)`. Для реального модуля установите `isImplemented = true` только после подключения игровой логики.
