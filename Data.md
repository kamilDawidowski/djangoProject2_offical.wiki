# Łączenie z bazą danych 👍 

W pliku settings.py w głównym projekcie modyfikujemy 👍 
* DATABASES = {
*     'default': {
*         'ENGINE': 'django.db.backends.postgresql',
*         'NAME': 'DatabaseGielda',
*         'USER': 'postgres',
*         'PASSWORD': 'xxxx',
*         'HOST': 'localhost'
*     }

* Komendy w django : pip install psycopg2 - Adapter do łaczenia
* manage.py makemigrations - z modelu tworzy migarcje
* manage.py migeate
* python manage.py sqlmigrate [nazwa aplikacji ] [0001]
# W trakcie zmiany modelu dołączenia klucza wystąpił błąd który rozwiązałem za pomocą komendy :
* python manage.py migrate --fake APPNAME zero
* This will make your migration to fake. Now you can run the migrate script

* python manage.py migrate APPNAME
* Tables will be created and you solved your problem.. Cheers!!!