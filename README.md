# Rent-A-Car (Django)

Spletni sistem za izposojo vozil, zgrajen v ogrodju Django.


## Struktura projekta

- cars/          Aplikacija za vozila (models.py, views.py, urls.py, predloge)
- config/        Konfiguracija projekta (settings.py, glavni urls.py)
- templates/     Skupne predloge (base.html, cars/car_detail.html, cars/car_list.html)
- static/        Statične datoteke (css/style.css)
- manage.py      Django ukazni vmesnik
- requirements.txt Seznam Python paketov


## Zagon projekta lokalno

1. Kloniranje in prehod v mapo
   git clone <url-do-repozitorija>
   cd rentacar

2. Virtualno okolje (.venv)
   Če še ne obstaja:
   python -m venv .venv

   Aktivacija (Windows PowerShell):
   .\.venv\Scripts\Activate.ps1

   Če PowerShell blokira zagon skripte (ExecutionPolicy / running scripts is disabled):
   Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
   (ali samo za trenutno okno: powershell -ExecutionPolicy Bypass -File .\.venv\Scripts\Activate.ps1)

   Aktivacija (macOS / Linux):
   source .venv/bin/activate

3. Namestitev odvisnosti
   pip install -r requirements.txt

4. Baza podatkov in admin račun
   python manage.py makemigrations
   python manage.py migrate
   python manage.py createsuperuser

5. Zagon strežnika
   python manage.py runserver

   Aplikacija: http://127.0.0.1:8000/
   Admin:      http://127.0.0.1:8000/admin/


## Git potek dela

1. Posodobi main in ustvari novo vejo
   git checkout main
   git pull origin main
   git checkout -b feature/ime-naloge

2. Shramba in potisk sprememb
   git add .
   git commit -m "Opis sprememb"
   git push -u origin feature/ime-naloge

3. Pregled
   Odpri Pull Request v main in dodeli pregledovalca.


## Pogoste težave

- PowerShell blokira .venv skripto:
  Zaženi Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser in nato znova .\.venv\Scripts\Activate.ps1.

- Napaka pri "git pull main":
  Vedno uporabi "git pull origin main" (ali "git fetch origin main" + "git merge origin/main").

- Aktivne veje ni mogoče izbrisati:
  Preklopi na drugo vejo ("git checkout main") ali ponastavi trenutno vejo na main ("git reset --hard main").

- 404 na /:
  Preveri, ali je v cars/urls.py registrirana prazna pot '' za seznam vozil.

- 404 na /car/<id>/:
  Ob neobstoječem ID-ju get_object_or_404 pravilno vrne 404; obstoječe ID-je preveri v bazi ali v /admin/.

- ModuleNotFoundError: No module named 'config.models':
  Uvoz modela ("from .models import Car") sodi v cars/views.py, ne v config/urls.py.