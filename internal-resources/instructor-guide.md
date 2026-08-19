<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Instructor Guide</span>
</h1>

## Purpose

This lab transfers the two-day Hoot backend lesson into a smaller unauthenticated CRUD problem. Students build a backend from scratch for the supplied Students React Frontend. The narrowed domain leaves enough repetition to reinforce Django's structure without repeating the Hoot code line for line.

## Assignment sequence

### End of Day 1

Assign only:

1. [Setup](../setup/README.md)
2. [Day 1: The Data Layer](../day-one-data-layer/README.md)

Students should stop after proving the serializer in the shell. They do not need to create URLs or views before those topics are taught.

### End of Day 2

Students continue with:

1. [Day 2: Build the CRUD API](../day-two-crud-api/README.md)
2. [Connect the Students React Frontend](../connect-students-react-frontend/README.md)
3. [Submission](../submission/README.md)

## Suggested pacing

| Stage | Time | Instructor checkpoint |
| --- | ---: | --- |
| Repository, environment, and settings | 30 min | `python manage.py check` and initial migrations succeed. |
| Model and migration | 35 min | `showmigrations api` displays `[X]`. |
| Serializer and shell verification | 40 min | `_id` is a string and keys use camelCase. |
| Views and URLs | 50 min | All five methods work in Postman. |
| Error-path testing | 25 min | Students can produce and explain `400` and `404`. |
| CORS and frontend connection | 30 min | Browser requests appear in the Django terminal. |
| Persistence and submission | 15 min | Refresh and SQL query show matching data. |

## Deliberately outside the lab

- JWT or session authentication
- Django's User model
- ownership and permissions
- related models
- viewsets, routers, generic views, or class-based views
- deployment
- image uploads

These omissions are intentional. Students already face a new language, ORM, serializer layer, URL system, settings file, and relational database workflow.

## Important frontend behaviors

The supplied frontend creates several non-obvious backend requirements:

| Frontend behavior | Backend consequence |
| --- | --- |
| It compares `student._id === studentId`. | `_id` must be serialized as a string, not a JSON number. |
| It requests `/students` without a final slash. | Django URL patterns should also omit the final slash. |
| Every service calls `res.json()`, including delete. | Delete must return JSON rather than an empty `204`. |
| Forms send `favoriteFood` and `favoriteEmoji`. | The serializer must map camelCase API fields to snake_case model fields. |
| Details currently find a student in the list held by `App.jsx`. | List shape is critical; still require a conventional detail endpoint and test it directly. |
| The Vite variable is read only at startup. | Restart the frontend after creating `.env`. |

Do not encourage students to edit the React source to work around one of these mismatches. The point is to practice building to an existing client contract.

## Day 1 checkpoint questions

Ask students to show and explain:

1. Which command creates a migration file and which command changes PostgreSQL?
2. Why are model fields snake_case while JSON fields are camelCase?
3. Why is `_id` a serializer `CharField` even though Django generated an integer primary key?
4. What evidence proves that validation failed without saving a row?

## Day 2 checkpoint questions

Ask students to show and explain:

1. Why does the list serializer need `many=True`?
2. What would happen if the update serializer did not receive the existing instance?
3. Why does delete return `200` with JSON instead of `204` in this particular frontend contract?
4. Why can Postman succeed while the browser reports a CORS failure?
5. How does a browser refresh help distinguish React state from persisted database data?

## Common recovery priorities

1. Run `python manage.py check` before debugging React.
2. Test the same method and URL directly in Postman.
3. Compare the response JSON with the four-field contract.
4. Inspect the Django terminal status code.
5. Only then inspect CORS, the Vite environment variable, or React's Network request.

## Evaluation guidance

A complete submission should prioritize behavior over stylistic perfection. Mark incomplete when a core CRUD method fails, the response shape does not work with the unmodified frontend, migrations are absent, or private environment values are committed.

Minor naming differences in Python functions are acceptable if URLs and behavior match. The model should retain Pythonic snake_case names because serializer translation is an explicit learning objective.

The full reference implementation is in [Instructor Solution](./instructor-solution.md).

