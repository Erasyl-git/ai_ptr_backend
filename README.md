<h2>создайте виртуальное окружение</h2>

python -m venv venv

<h2>установите зависимости</h2>

pip install -r req.txt

сделайте миграции

python manage.py makemigrations
python manage.py migrate

<h2>запустите сервер</h2>

python manage.py runserver


<h4>если требуется зайти в админ панель, зайтиде по ссылке</h4>

"http://127.0.0.1:8000/admin"

LOGIN: admin
PASSWORD: admin


