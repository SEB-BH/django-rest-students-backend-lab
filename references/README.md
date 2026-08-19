<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Reference Guide</span>
</h1>

Use this page when you know the concept but cannot remember the Django name, command, or file. It is a reference, not a second walkthrough.

## Express/Mongoose to Django translation

| Familiar idea | Django/DRF equivalent | Main location |
| --- | --- | --- |
| Express application configuration | Django project settings | `student_api/settings.py` |
| Express router | Django URL configuration | `student_api/urls.py`, `api/urls.py` |
| Controller function | DRF view function | `api/views.py` |
| Mongoose schema/model | Django model | `api/models.py` |
| Mongoose validation plus response shaping | DRF serializer | `api/serializers.py` |
| `req.body` | `request.data` | View function |
| `res.json(data)` | `Response(data)` | View function |
| `Model.find()` | `Model.objects.all()` | View or shell |
| `Model.findById(id)` | `get_object_or_404(Model, pk=id)` | View function |
| `npm install` dependency list | `requirements.txt` and `pip install` | Project root |
| MongoDB collection | PostgreSQL table | Database |

## Request journey

When React sends `POST /students`, follow the request in this order:

1. `src/services/students.js` builds the URL, method, headers, and JSON body.
2. `student_api/urls.py` sends the request into the app URL file.
3. `api/urls.py` matches `students` and selects the view.
4. `api/views.py` selects its `POST` branch.
5. `api/serializers.py` validates and translates the incoming fields.
6. `api/models.py` describes the row Django saves in PostgreSQL.
7. The serializer shapes the saved model as JSON.
8. The view returns the response and React adds it to state.

This sequence helps narrow down errors. A `404` usually points toward URLs or a missing record. A `400` usually points toward request data or serializer validation. A browser CORS message usually points toward settings.

## Model and serializer names

The database and Python use snake_case:

```plaintext
name
favorite_food
favorite_emoji
```

The API and JavaScript use their existing frontend names:

```plaintext
_id
name
favoriteFood
favoriteEmoji
```

The serializer is the translation boundary. Do not rename Django model fields to camelCase, and do not rewrite the React components to use snake_case.

## Common DRF serializer patterns

Serialize one existing object:

```python
serializer = StudentSerializer(student)
```

Serialize a collection:

```python
serializer = StudentSerializer(students, many=True)
```

Validate data for a new object:

```python
serializer = StudentSerializer(data=request.data)
```

Validate data for an existing object:

```python
serializer = StudentSerializer(student, data=request.data)
```

Only call `.save()` after `.is_valid()` returns `True`.

## Status codes used in this lab

| Code | Meaning | Lab example |
| ---: | --- | --- |
| `200` | Request succeeded | List, show, update, or delete |
| `201` | A record was created | Create student |
| `400` | Submitted data is invalid | A required field is missing |
| `404` | The requested record does not exist | Student ID is missing |
| `405` | The path exists, but the method is not allowed | `PATCH /students` |
| `500` | Unhandled backend/configuration problem | Database table was not migrated |

## Command reference

Activate the environment on macOS:

```bash
source .venv/bin/activate
```

Activate it in Windows Git Bash:

```bash
source .venv/Scripts/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create and apply model changes:

```bash
python manage.py makemigrations
python manage.py migrate
```

Inspect migration state:

```bash
python manage.py showmigrations api
```

Check project configuration:

```bash
python manage.py check
```

Open the Django shell:

```bash
python manage.py shell
```

Start the server:

```bash
python manage.py runserver
```

Connect to PostgreSQL:

```bash
psql students_api
```

## Public API reminder

This lab intentionally uses DRF's default public access. You should not need any of the following:

- `djangorestframework-simplejwt`;
- JWT settings;
- `Authorization: Bearer ...` headers;
- `request.user`;
- a User foreign key; or
- ownership checks.

If a student endpoint returns `401 Unauthorized` or `403 Forbidden`, compare your settings with the lab rather than adding a token to the frontend.

