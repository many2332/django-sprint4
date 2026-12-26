# Блогикум. Часть 3. Формы в Django

Финальный проект спринта 6. В приложении можно зарегистрироваться,
редактировать свой профиль, публиковать записи с изображениями и оставлять
комментарии. Редактирование и удаление записей и комментариев доступны их
авторам. Публикации можно запланировать на будущую дату.

## Запуск на Windows

Открой терминал в папке проекта, где лежат `requirements.txt` и `db.json`:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe blogicum/manage.py migrate
.\.venv\Scripts\python.exe blogicum/manage.py loaddata db.json
.\.venv\Scripts\python.exe blogicum/manage.py runserver
```

Команда `loaddata` нужна для наполнения пустой базы примерами. Если в базе
уже есть твои данные из части 2, достаточно выполнить `migrate`: загрузку
примеров в этом случае пропусти.

После запуска открой http://127.0.0.1:8000/. Для входа в админку создай
пользователя командой
`.\.venv\Scripts\python.exe blogicum/manage.py createsuperuser`
и зайди на http://127.0.0.1:8000/admin/. Категории и местоположения
добавляются в админке. Письма сброса пароля сохраняются в
`blogicum/sent_emails/`.

## Проверка

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe -m flake8 blogicum
```

На Linux и macOS создай окружение через `python3.12 -m venv .venv`
и используй `.venv/bin/python` вместо `.\.venv\Scripts\python.exe`.
