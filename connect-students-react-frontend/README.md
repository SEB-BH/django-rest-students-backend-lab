<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Connect the Students React Frontend</span>
</h1>

**Day 2 · Part 2**

## Goal

Allow the separate Vite application to call Django, configure its backend URL, and prove that the complete browser flow persists data in PostgreSQL.

Complete the direct Postman tests before this section. If a route fails in Postman, React will not fix it.

## Setup

You will need the Students Frontend code for this part of the lab.  Either find it in your `lectures` directory and run it using `npm run dev` or [clone down our class version here (called `fetching-data-in-react-lecture`)](https://github.com/SEB-14-Bahrain/fetching-data-in-react-lecture).

## Exercise 1: Allow the frontend origin

During development, the applications use different origins:

```plaintext
Students React Frontend: http://localhost:5173
Django backend:          http://localhost:8000
```

Because the ports differ, the browser requires the backend to send CORS permission headers.

In `student_api/settings.py`, confirm that:

- `corsheaders` is in `INSTALLED_APPS`;
- `corsheaders.middleware.CorsMiddleware` appears before Django's common middleware; and
- the two usual Vite origins are allowed.

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
]
```

Do not use `CORS_ALLOW_ALL_ORIGINS = True`. List the known classroom origins instead.

If Vite starts on a different port, such as `5174`, add the exact origin Vite displays to this list.

## Exercise 2: Configure the Students React Frontend

In the root of the provided **Students React Frontend**, create `.env` (if it doesn't already exist).  Otherwise simply open `.env` and change this variable:

```plaintext
VITE_BACK_END_SERVER_URL=http://localhost:8000
```

Do not add a trailing slash. The existing service file adds `/students`.

Vite reads environment variables when it starts. Stop and restart the frontend development server after creating or changing `.env`.

## Exercise 3: Run both applications

Keep two terminals visible.

### Backend terminal

macOS:

```bash
cd ~/code/ga/labs/django-rest-students-backend
source .venv/bin/activate
python manage.py runserver
```

Windows Git Bash uses:

```bash
source .venv/Scripts/activate
```

### Frontend terminal

```bash
cd <path-to-students-react-frontend>
npm install
npm run dev
```

Open the URL Vite displays. Watch the Django terminal while using the frontend; each request should display its method, path, and status code.

## Exercise 4: Complete the browser CRUD flow

- [ ] Open the student list and see the sample student from Day 1.
- [ ] Add a new student.
- [ ] Open the new student's details page.
- [ ] Edit the student's favorite food or emoji.
- [ ] Refresh the browser and confirm the edit remains.
- [ ] Delete the student.
- [ ] Refresh again and confirm the student remains deleted.

The refresh checks are important. React state can make a change appear successful even when PostgreSQL was never updated.

## Exercise 5: Confirm PostgreSQL directly

Create a student from React and connect to the database in a third terminal:

```bash
psql students_api
```

List the app tables:

```sql
\dt api_*
```

Query the student table:

```sql
SELECT id, name, favorite_food, favorite_emoji
FROM api_student
ORDER BY id;
```

Confirm the record created in React appears. Exit with:

```sql
\q
```

## Integration troubleshooting

| Symptom | Most likely cause | First check |
| --- | --- | --- |
| Browser reports a CORS error | Origin missing or middleware misplaced | Compare the browser URL with `CORS_ALLOWED_ORIGINS`. |
| Frontend calls `undefined/students` | Vite did not load `.env` | Check the variable name and restart `npm run dev`. |
| `POST` reports a trailing-slash runtime error | Django route ends in `/` but the frontend route does not | Define `path("students", ...)` without the slash. |
| List renders but details say not found | `_id` is a number while the URL parameter is a string | Check the serializer uses a `CharField` sourced from `pk`. |
| Create returns `400` | Request keys and serializer fields do not match | Compare `favoriteFood`/`favoriteEmoji` letter for letter. |
| Update creates a duplicate | Serializer was not given the existing instance | Pass the student as the serializer's first argument. |
| Delete changes the database but React throws | Backend returned an empty response | Return a JSON confirmation object. |
| Edit page crashes after a hard refresh | The supplied form renders before the student list finishes loading | For the required flow, enter edit from the loaded details page; this frontend loading edge case is outside the backend lab. |
| Postman works but the browser fails | Browser-only configuration issue | Check CORS and the frontend `.env`. |
| `relation api_student does not exist` | Migration was not applied | Run `makemigrations`, `migrate`, and `showmigrations api`. |


## Level Ups 🚀

Complete one level-up without changing the required response fields:

- Add a case-insensitive alphabetical ordering test in the Django shell.
- Add model or serializer validation that rejects whitespace-only names.
- Register Student in Django admin and customize `list_display`.
- Add `GET /health` that returns `{ "status": "ok" }`.
- Write one automated API test for `POST /students` and one for invalid data.