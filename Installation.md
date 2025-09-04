# Установка проекта SWEET BOY

Ниже приведена пошаговая инструкция для локального запуска проекта.  

---

## 1. Клонирование репозитория

```bash
git clone https://github.com/<ваш_репозиторий>/sweet-boy.git
cd sweet-boy
```

## 2. Создание виртуального окружения

Для Linux / Mac:
```bash
python -m venv venv
source venv/bin/activate
```

Для Windows:
```bash
python -m venv venv
venv\Scripts\activate
```

## 3. Установка зависимостей
```bash
pip install -r requirements.txt
```


## 4. Настройка базы данных
* Проект поддерживает PostgreSQL и MySQL.
* Отредактируйте файл ```settings.py```, указав параметры подключения к вашей базе данных.
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'sweet_boy_db',
        'USER': 'postgres',
        'PASSWORD': 'пароль',
        'HOST': 'localhost',
        'PORT': '5432',
    }
}
```

## 5. Миграции
```bash
python manage.py migrate
```

## 6. Создание суперпользователя (опционально)
```bash
python manage.py createsuperuser
```

## 7. Запуск проекта
```
python manage.py runserver
```

⚡ Рекомендация: для работы уведомлений через Telegram и фоновых задач используйте Celery и настройте брокер (Redis / RabbitMQ).
