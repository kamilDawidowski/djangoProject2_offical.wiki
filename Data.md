# Łączenie z bazą danych 👍 

W pliku settings.py w głównym projekcie modyfikujemy 👍 
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'DatabaseGielda',
        'USER': 'postgres',
        'PASSWORD': 'xxxx',
        'HOST': 'localhost'
    }

Komendy w django : pip install psycopg2