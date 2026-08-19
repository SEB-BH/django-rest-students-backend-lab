<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Setup</span>
</h1>

**Day 1 · Part 1**

## Goal

Create a new backend repository, virtual environment, PostgreSQL database, Django project, and Django app. At the end of setup, Django should start without configuration or database errors.

The commands closely follow the setup completed during the Hoot backend lesson. Read each checkpoint before moving on; a setup problem will make every later error harder to interpret.

## Create and clone the repository

Create a GitHub repository named `django-rest-students-backend`, then clone it into your labs directory.

```bash
cd ~/code/ga/labs
git clone https://github.com/<your-github-username>/django-rest-students-backend.git
cd django-rest-students-backend
code .
```

Replace the placeholder with your GitHub username. Keep this backend _beside_ the Students React Frontend, not inside it.

## Create a virtual environment

macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Windows Git Bash:

```bash
python -m venv .venv
source .venv/Scripts/activate
```

After activation, use `python` for the remaining Python commands on both operating systems. Your prompt should begin with `(.venv)`.

## Add the dependencies

Create `requirements.txt` with these packages:

```plaintext
Django>=5.2,<5.3
djangorestframework>=3.16,<4
django-cors-headers>=4,<5
psycopg[binary]>=3.2,<4
python-dotenv>=1,<2
```

Install them:

```bash
pip install -r requirements.txt
```

There is deliberately no Simple JWT dependency. This API is public.

## Protect local files

Create `.gitignore`:

```plaintext
.DS_Store
.venv/
__pycache__/
*.py[cod]
.env
db.sqlite3
```

## Create the PostgreSQL database

```bash
createdb students_api
```

The database begins empty. Django migrations will create its tables.

## Create the Django project and app

```bash
django-admin startproject student_api .
python manage.py startapp api
```

The dot after `student_api` tells Django to use the current folder rather than create an unnecessary extra project folder.

Your important files should now look like this:

```plaintext
django-rest-students-backend/
├── .venv/
├── api/
│   ├── migrations/
│   ├── admin.py
│   ├── apps.py
│   ├── models.py
│   └── views.py
├── student_api/
│   ├── settings.py
│   └── urls.py
├── manage.py
└── requirements.txt
```

## Add environment variables

Create `.env` beside `manage.py`:

```plaintext
SECRET_KEY=replace-this-with-a-long-random-string
DATABASE_ENGINE=django.db.backends.postgresql
DATABASE_NAME=students_api
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

You can generate a classroom secret key with:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Many local PostgreSQL installations can leave the username and password blank. EDB users will commonly set `DATABASE_USER=postgres` and enter their PostgreSQL password.

Create `.env.example` with the same variable names but no private value:

```plaintext
SECRET_KEY=
DATABASE_ENGINE=django.db.backends.postgresql
DATABASE_NAME=students_api
DATABASE_USER=
DATABASE_PASSWORD=
DATABASE_HOST=localhost
DATABASE_PORT=5432
```

## Configure `settings.py`

Use the Hoot backend setup lesson as your guide. Your configuration must accomplish all of the following:

- import `os` and `load_dotenv`;
- load `.env` after `BASE_DIR` is defined;
- read `SECRET_KEY` from the environment;
- add `corsheaders`, `rest_framework`, and `api` to `INSTALLED_APPS`;
- add CORS middleware before Django's common middleware; and
- replace the SQLite configuration with a PostgreSQL `DATABASES` configuration that reads the six database variables.

Do **not** add JWT authentication classes or a global `IsAuthenticated` permission. DRF allows public access by default, which is what this lab requires.

<details>
<summary>Need a settings hint?</summary>

Your PostgreSQL configuration needs this general shape:

```python
DATABASES = {
    "default": {
        "ENGINE": os.getenv("DATABASE_ENGINE"),
        "NAME": os.getenv("DATABASE_NAME"),
        # Add USER, PASSWORD, HOST, and PORT.
    }
}
```

The CORS package must be listed in `INSTALLED_APPS`, and its middleware must run before `django.middleware.common.CommonMiddleware`.

</details>

## Verify setup

Create Django's built-in tables and check the project:

```bash
python manage.py migrate
python manage.py check
python manage.py runserver
```

Visit [http://localhost:8000](http://localhost:8000). The Django success page is enough at this stage.

Stop the server with `Ctrl+C`, then make a commit:

```bash
git add .
git commit -m "Set up Django REST project and database"
git push
```
