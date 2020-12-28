# # Aplikacja do wyświetlania danych giełdowych 
## # Projekt zostaje wykonany na zaliczenie zajęć z pythona.
### # Jest to pierwsze dotkniecie DJANGO.


Komendy potrzebne do wystartowania projektu :



*  pip install ( nazwa dowolnej biblio ) 
*  python manage.py migrate 
*  python manage.py createsupeuser
*  python manage.py runserver
*  python manage.py runserver 8080
*  python manage.py startapp (nazwa)
*  python manage.py migrate
*  python manage.py makemigrations



Użycie biblioteki Requests do pobierania plików csv z dowlolnej strony. Alternatywą dla nas jest BiutfulSoup, która pobieraz zawartość html tej strony.
Kroki 👍 
1.Importowamnie biblioteki :  import urllib.request

## Funkcja tam przypisuje zależnie od adresu strony przypisać ja do zmiennej.


* print("Wybierz plik ")
* name = input("Podaj skrót spółki : ")
* www = 'https://stooq.pl/q/d/l/?s=' + name + '&i=d'

## Funkcja ralizująca pobranie 👍 

* def download(csv_url):
*     with urllib.request.urlopen(csv_url) as response :
*         csv = response.read()
*         csv_str = str(csv)
*         lines = csv_str.split("\\n")
*         dest_url = r'dane' + name + '.csv'
*         fx = open(dest_url, "w")
*         for line in lines:
*             fx.write(line + '\n')
*         fx.close()
