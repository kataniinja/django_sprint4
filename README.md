# Блогикум — спринт 4

Django-приложение с регистрацией, профилями, публикациями, изображениями, комментариями и пагинацией. Публикации и комментарии могут изменять и удалять только их авторы.

## Запуск (Windows PowerShell)

Рекомендуется Python 3.10 для оригинального набора зависимостей Практикума.
Из корня репозитория:

```powershell
py -3.10 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python blogicum/manage.py migrate
python blogicum/manage.py runserver
```

Сайт: http://127.0.0.1:8000/. Администрирование: /admin/.
Создать администратора: `python blogicum/manage.py createsuperuser`.
Дамп данных загружается по желанию: `python blogicum/manage.py loaddata db.json`.

## Тестирование

Из корня репозитория с активированным окружением:

```powershell
python -m pytest
python -m flake8 blogicum
```

Изображения хранятся в `blogicum/media/`, письма — в `blogicum/sent_emails/`.
Готовые шаблоны и тесты Практикума сохранены без изменений.
