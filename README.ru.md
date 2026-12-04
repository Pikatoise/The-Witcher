<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">The-Witcher</h1>
<p align="center">Русскоязычный учебник по вселенной «Ведьмака» для Windows с тестами на время.</p>
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия на код: MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
</p>
<p align="center"><a href="#возможности">Возможности</a> · <a href="#скриншоты">Скриншоты</a> · <a href="#быстрый-старт">Быстрый старт</a></p>

<p align="center"><img src="docs/assets/screenshots/course-progress.png" alt="Экран ученика с пятью пройденными темами, оценками и результатом итогового теста"></p>

## О проекте

The-Witcher создан летом 2022 года в рамках учебной практики. Он объединяет иллюстрированную теорию и тесты о вселенной, трёх играх и сериале. Учащиеся могут следить за своим прогрессом, а преподаватели — просматривать результаты по группам.

## Возможности

- Пять глав с тестами на время с выбором ответа и итоговое тестирование.
- Последовательное открытие глав, оценки, прогресс и списки вопросов с правильными и неправильными ответами.
- Локальные учётные записи учащихся и администраторов с возможностью возобновить последнюю сессию.
- Управление учётными записями, диаграммы по группам, редактирование и экспорт файлов с вопросами для администраторов.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET Framework и Windows Forms">
</picture>

## Технические решения

### Редактируемые вопросы

По умолчанию приложение загружает тесты из встроенных ресурсов. Локальный файл от `T1.txt` до `T5.txt` или `F.txt` для итогового теста заменяет соответствующий набор вопросов. Администратор может экспортировать встроенные наборы и использовать их как основу для редактирования.

## Скриншоты

<p align="center"><img src="docs/assets/screenshots/chapter.png" alt="Первая глава об истории вселенной «Ведьмака» с кнопкой запуска теста"></p>

*Теория по главе.*

<p align="center"><img src="docs/assets/screenshots/timed-quiz.png" alt="Тест с обратным отсчётом и вариантами ответов"></p>

*Тест по главе.*

<p align="center"><img src="docs/assets/screenshots/group-results.png" alt="Две диаграммы по пройденным главам и выставленным оценкам"></p>

*Статистика прохождения и оценок в интерфейсе администратора.*

## Быстрый старт

Понадобятся Windows, Git и Visual Studio с рабочей нагрузкой **Разработка классических приложений .NET** и **пакетом нацеливания .NET Framework 4.8**.

Клонируйте и соберите решение в Developer PowerShell для Visual Studio.

```powershell
git clone https://github.com/Pikatoise/The-Witcher.git
cd The-Witcher
msbuild .\TheWitcher.sln /t:Rebuild /p:Configuration=Release
.\TheWitcher\bin\Release\TheWitcher.exe
```

Приложение откроет русскоязычное окно входа и создаст файлы данных в папке `Documents\TheWitcherBook`, внутри папки «Документы» Windows. После первого запуска закройте приложение и добавьте в созданный пустой `db.txt` одну строку с вымышленной учётной записью учащегося.

```text
demo-student demo-local user true AnnaSokolova DEMO-2022
```

Запустите приложение снова и войдите с логином `demo-student` и паролем `demo-local`. Выберите **1: История вселенной**, чтобы открыть первую главу. Данные учётных записей, включая пароли, хранятся открытым текстом. Для демонстрации используйте вымышленные данные.

## Лицензия

Авторский исходный код проекта распространяется по [лицензии MIT](LICENSE). Права на сторонние иллюстрации и материалы по «Ведьмаку» принадлежат соответствующим правообладателям. Условия их повторного использования в репозитории не указаны.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
