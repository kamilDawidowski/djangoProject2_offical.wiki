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
* manage.py makemigrations - z modelu tworzy tabele

* python manage.py sqlmigrate Str_2_main 0001

* python manage.py migrate --fake APPNAME zero
* This will make your migration to fake. Now you can run the migrate script

* python manage.py migrate APPNAME
* Tables will be created and you solved your problem.. Cheers!!!