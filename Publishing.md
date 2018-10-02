# Шаг № 1

Изменить в файле _build.gradle_ строку:

```text
version '0.0.1-SNAPSHOT'
```

на:

```text
version '0.0.2'
```

Т.е. нужно убрать **-SNAPSHOT** и увеличить версию.
Сценарий _maven-push.gradle_ так написан, что по наличию строки **SNAPSHOT**
определяется является ли билд релизным.
После публикации нужно снова добавить постфикс **-SNAPSHOT**.

Также нужно изменить в файле _gradle.properties_ строку:

```text
VERSION_NAME=0.0.1
```

на:

```text
VERSION_NAME=0.0.2
```

# Шаг № 2

Запустить shell-скрипт _publi.sh_ предварительно прописав в нём путь к Gradle.

# Шаг № 3

Открыть [OSSRH web UI](https://oss.sonatype.org/#welcome).

Найти свою библиотеку в разделе ‘staging’:

![Staging Library](Images/StagingLibrary.png)

Нажать на кнопку ‘Close’:

![Close Button](Images/CloseButton.png)

Закрытие означает готовность к релизу.
В качестве альтернативы можно выбрать ‘dropping’ - удаление.

Дождаться успешного закрытия:

![Closing Went Fine](Images/ClosingWentFine.png)

Нажать на кнопку ‘Release’:

![Realese Button](Images/RealeseButton.png)
