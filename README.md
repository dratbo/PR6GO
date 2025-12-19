<h1 align="center"> Привет! Я <a target="_blank"> Кармеев Артур из группы ЭФМО-01-25 </a> 
<img src="https://github.com/blackcater/blackcater/raw/main/images/Hi.gif" height="32"/></h1>
<h3 align="center"> Данная практика была выполнена супер поздно (19.12.2025)!</h3>


<h3 align="center"> Практика №6</h3>
<h3 align="center">Тема: Использование ORM (GORM). Модели, миграции и связи между таблицами.</h3>


## Структура работы:)
    └── pz6-gorm/
      ├── go.mod
      ├── go.sum
      ├── internal/
      │   ├── models/
      │   │   └── models.go
      │   ├── httpapi/
      │   │   ├── handlers.go
      │   │   └── router.go
      │   └── db/
      │       └── postgres.go
      └── cmd/
          └── server/
              └── main.go


## 1.	Краткое описание, зачем ORM и чем помог GORM 

ORM позволяет нам раслабиться и зачилиться, потому что больше не надо альтабаться и прописывать обычные SQL запросики. А GORM это библиотека в GO со всем нужными приколами, с помощью которой таблички сами создаются и сами мигрируют, так еще приколы с "управление связями между сущностями (один-ко-многим, многие-ко-многим) и выполнение CRUD-операций". В общем ускоряет процесс работы, причем заметно, ставим лайк тому кто это придумал!


## 2. Скриншоты работы

Запускаем сервак

<img width="974" height="143" alt="image" src="https://github.com/user-attachments/assets/4a0ee2c8-d4b0-4bc6-9473-18f8b56799e8" />


Проверяем что с ним всё норм

<img width="974" height="670" alt="image" src="https://github.com/user-attachments/assets/ecbb2c25-b148-40b9-9b7f-31d1262baad5" />


Создаем user

<img width="974" height="501" alt="image" src="https://github.com/user-attachments/assets/18770bac-36c6-4970-a9fa-100cd925c3bf" />


Создаем заметки

<img width="974" height="303" alt="image" src="https://github.com/user-attachments/assets/a43eb6b4-68ba-4411-9b04-ac6dada31494" />


Проверяем заметки у пользователя

<img width="974" height="520" alt="image" src="https://github.com/user-attachments/assets/59c6f994-6d45-4803-9da4-440869e90b70" />

Вот скрины из БД

<img width="1060" height="573" alt="image" src="https://github.com/user-attachments/assets/a4bdb329-6da8-4c51-b6e4-768d9b3d9783" />
<img width="1033" height="599" alt="image" src="https://github.com/user-attachments/assets/e6e3f3cf-ad91-4387-a26a-478ba72f3b5b" />
<img width="857" height="603" alt="image" src="https://github.com/user-attachments/assets/a499edcc-ed57-41c2-a36c-e45789bf0a51" />
<img width="1457" height="684" alt="image" src="https://github.com/user-attachments/assets/05f0cc8d-a9f1-4449-8194-cc76828d3497" />


## 3. С какими проблемами столкнулся

1) Прикол в файле "Практического задания"

    При создании говорили создать директорию "http", а в скриншоте видно ложную инфу "httpapi". Короче просто папку переименовал в httpapi

<img width="581" height="304" alt="image" src="https://github.com/user-attachments/assets/0bf88f8b-97c8-4226-b5d7-c49cd263fdc2" />


2) PowerShell полное говно, если в нем прописывать запросы, где будет русский язык, то будут тупо знаки вопросика. Короче на английском написал и норм. Вообще можно просто в запросе каждый раз указывать UTF-8, но мне было лень, поэтому просто написал на английском.


## 4. Контрольные вопросы

1)	Что такое ORM и зачем она нужна, если есть database/sql? Приведите 2–3 плюса и 1–2 минуса.

  Ну эна этот вопрос я ответил выше. Плюсы, удобно, ускоряет работы, нету вечных альтабов на ноутбуке, и так куча вкладок с гпт, так ещё надо в pgAdmin альтабаться. Минусы, если большой проект, то анлучко, придется идти писать SQL запросы. В общем для учебы и MVP GROM топчик.

2) Что делает AutoMigrate? В каких случаях его недостаточно?

 AutoMigrate автоматически создаёт/обновляет таблицы в БД по структурам Go-моделей. Он добавляет недостающие поля, индексы и связи, но не удаляет существующие колонки и не изменяет типы данных.

3) Чем Preload отличается от обычного Find/First? Когда его применять?

  Preload выполняет отдельные запросы (или JOIN) для загрузки связанных данных, тогда как Find/First возвращает только поля основной модели.

4) Как в GORM обработать ошибку нарушения уникального индекса? Что вернёт БД/драйвер?

  При нарушении уникального индекса БД/драйвер возвращает ошибку с кодом SQLSTATE 23505 (unique_violation). GORM передаёт её как обычную ошибку.

Надеюсь на тройбан потянет
   

