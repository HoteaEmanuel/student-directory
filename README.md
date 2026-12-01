# Student Directory

Exercitiu de aprofundare pentru cursurile 7 si 8 de Tehnologii Web, 2026-2027. Serviciu REST in Django care expune o lista de studenti.

## Instalare si rulare

Python 3.10+ (testat cu Python 3.14.7 si Django 5.2.19).

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py test students
python manage.py runserver
```

Pe Windows, activarea mediului virtual se face cu `.\.venv\Scripts\Activate.ps1`.

Endpoint-uri: `GET /api/students/`, `GET /api/students/<id>/`, `GET /api/health/`.

## E1 - Structura proiectului

| Fisier | Rol |
| --- | --- |
| `config/settings.py` | Configuratia proiectului: aplicatiile instalate (`INSTALLED_APPS`), middleware-ul, baza de date SQLite, `ROOT_URLCONF`, `ALLOWED_HOSTS`, `DEBUG`. |
| `config/urls.py` | Tabelul de rute principal. Trimite `admin/` catre panoul de administrare si tot ce incepe cu `api/` catre `students.urls`. |
| `students/urls.py` | Rutele aplicatiei: asociaza fiecare adresa (`students/`, `students/<int:student_id>/`, `health/`) cu o functie din `views.py`. |
| `students/views.py` | Logica aplicatiei: lista `STUDENTS` si functiile `student_list`, `student_detail`, `health`, care primesc cererea si returneaza un raspuns JSON. |
| `students/tests.py` | Testele automate, rulate cu `python manage.py test students`, care apeleaza endpoint-urile prin Django Test Client. |

**Traseul unei cereri HTTP.** Serverul (WSGI/ASGI, prin `wsgi.py` sau `asgi.py`) primeste cererea si Django creeaza un obiect `HttpRequest`. Acesta trece prin middleware (de exemplu securitate, sesiuni, CSRF). Django ia `ROOT_URLCONF` din `settings.py` si parcurge `urlpatterns` din `config/urls.py`. La prefixul `api/` continua in `students/urls.py`, unde gaseste prima ruta care se potriveste cu restul adresei si extrage parametrii (de exemplu `student_id`). Apeleaza functia de view asociata, care returneaza un obiect de tip raspuns (aici `JsonResponse`). Raspunsul parcurge din nou middleware-ul, in sens invers, si este trimis clientului. Daca nicio ruta nu se potriveste, Django returneaza 404.

## E2 - Ce s-a implementat

- `student_list`: accepta doar GET (`@require_GET`); orice alta metoda primeste 405.
- `student_detail`: cauta studentul in `STUDENTS`; returneaza 200 cu datele lui sau 404 cu `{"error": "Student inexistent"}`.
- `health`: returneaza 200 si `{"status": "ok"}`.
- `students/urls.py`: rutele pentru `students/<int:student_id>/` si `health/`.

## E3 - Rezultate

Versiuni: Python 3.14.7, Django 5.2.19.

Teste automate (`python manage.py test students`):

```text
Found 2 test(s).
System check identified no issues (0 silenced).
Creating test database for alias 'default'...
..
----------------------------------------------------------------------
Ran 2 tests in 0.003s

OK
Destroying test database for alias 'default'...
```

Cereri HTTP (`curl -i`, server pornit cu `runserver`):

```text
$ curl -i http://127.0.0.1:8765/api/students/
HTTP/1.1 200 OK
Content-Type: application/json
{"items": [{"id": 1, "name": "Ana Popescu", "year": 3}, {"id": 2, "name": "Radu Ionescu", "year": 3}]}

$ curl -i http://127.0.0.1:8765/api/students/2/
HTTP/1.1 200 OK
Content-Type: application/json
{"id": 2, "name": "Radu Ionescu", "year": 3}

$ curl -i http://127.0.0.1:8765/api/students/999/
HTTP/1.1 404 Not Found
Content-Type: application/json
{"error": "Student inexistent"}

$ curl -i http://127.0.0.1:8765/api/health/
HTTP/1.1 200 OK
Content-Type: application/json
{"status": "ok"}
```

POST catre `/api/students/`, prin Django Test Client (`python manage.py shell`):

```python
from django.test import Client, override_settings

with override_settings(ALLOWED_HOSTS=["testserver"]):
    response = Client().post("/api/students/")
    print(response.status_code)
```

Rezultat: `405`.

| Cerere | Rezultat |
| --- | --- |
| GET `/api/students/` | 200, lista studentilor |
| GET `/api/students/2/` | 200, Radu Ionescu |
| GET `/api/students/999/` | 404 |
| GET `/api/health/` | 200, `{"status": "ok"}` |
| POST `/api/students/` | 405 |

## E4 - Explicarea solutiei

1. **De ce GET pentru obtinerea informatiilor?** GET este metoda HTTP pentru citirea unei resurse. Este sigura (nu modifica datele de pe server) si idempotenta (aceeasi cerere repetata da acelasi rezultat), deci poate fi apelata, reincarcata sau pastrata in cache fara efecte secundare.

2. **`HttpResponse` vs `JsonResponse`.** `HttpResponse` este raspunsul general: contine orice text sau octeti, iar tipul continutului trebuie setat manual. `JsonResponse` este o subclasa care transforma dictionarul primit in JSON si seteaza automat antetul `Content-Type: application/json`.

3. **Cum gaseste Django functia pentru un URL.** Django parcurge, in ordine, rutele din `urlpatterns`, pornind de la `ROOT_URLCONF`. Rutele cu `include()` trimit restul adresei catre `urls.py` din aplicatie. Prima ruta care se potriveste decide functia de view, iar valorile din adresa (de exemplu `<int:student_id>`) sunt transmise ca argumente.

4. **De ce 404 cand studentul nu exista.** Codul 404 inseamna ca resursa ceruta nu a fost gasita. Adresa `/api/students/999/` este corecta ca sintaxa, dar nu exista nicio resursa cu acel identificator. Clientul primeste astfel informatia corecta, deosebita de 200 (succes) sau 400 (cerere gresita).

## Declararea utilizarii instrumentelor de inteligenta artificiala

Am folosit Claude Code (Anthropic) ca asistent pentru implementarea sectiunilor `TODO`, scrierea testului si redactarea acestui README. Am verificat rezultatul ruland testele automate (`python manage.py test students`), cererile `curl` si verificarea POST din Django Test Client, ale caror rezultate sunt incluse mai sus, si am citit si revizuit explicatiile din E1 si E4.
