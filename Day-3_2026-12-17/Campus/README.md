# Кампус 5.7 для Android

Откройте эту папку в Android Studio. Дождитесь синхронизации Gradle и запустите конфигурацию app на Android 11 или новее. Для сборки нужен Android SDK 37.0. В Windows собрать отладочную версию можно командой `./gradlew.bat assembleDebug`.

Для входа запустите Campus.Api.exe на компьютере по инструкции из папки API. В учебной сборке студент входит с почтой `student@example.test`, преподаватель с `teacher@example.test`. Общий демопароль — `campus-demo`.

Эмулятор обращается к `10.0.2.2:5080`. На телефоне эта сборка использует `192.168.1.141:5080` в той же локальной сети. При смене адреса измените IP в `app/src/main/java/ru/school/calendar/CampusWindows.java` и `app/src/debug/res/xml/network.xml`, затем пересоберите приложение. Для отдельного HTTPS-сервера задайте свойство Gradle `campusOrigin` с адресом сервера.

Мобильный интерфейс находится в `app/src/main/assets/mobile/`. Файл `windows.js` связывает экраны с API, а `CampusWindows.java` выполняет HTTP-запросы. Для журнала запросов в Logcat используйте фильтр `tag:CampusWindows`.
