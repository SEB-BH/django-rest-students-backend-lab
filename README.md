<h1>
  <span class="prefix">Django REST API Lab</span>
  <span class="headline">Students Backend</span>
</h1>

## About

Build a PostgreSQL-backed Django REST API for the provided **Students React Frontend**. The frontend is already complete; your job is to study the data it sends and expects, then create a backend that supports the full student CRUD flow.

This lab is assigned across two class days. On Day 1, complete only the project setup and data layer. After the remaining Django REST lessons on Day 2, finish the API routes and connect the two applications.

> This lab does **not** use JWT authentication. There are no users, tokens, ownership rules, or protected routes. Every student endpoint is public.

## Learning objectives

By the end of this lab, you will be able to:

- create a Django REST Framework project connected to PostgreSQL;
- define a Django model and apply migrations;
- use a serializer to validate input and shape frontend-compatible JSON;
- implement CRUD endpoints with function-based DRF views;
- configure URLs and CORS for a separate React frontend; and
- trace a request from React through Django to PostgreSQL and back.

## The frontend contract

The Students React Frontend expects these five operations:

| Method | Path | Successful response | Purpose |
| --- | --- | --- | --- |
| `GET` | `/students` | Array of student objects | List all students |
| `POST` | `/students` | New student object | Create a student |
| `GET` | `/students/:studentId` | One student object | Retrieve one student |
| `PUT` | `/students/:studentId` | Updated student object | Update a student |
| `DELETE` | `/students/:studentId` | JSON confirmation object | Delete a student |

Each student sent to React must have this shape:

```json
{
  "_id": "1",
  "name": "Aisha",
  "favoriteFood": "Machboos",
  "favoriteEmoji": "✨"
}
```

The spelling, capitalization, and data types are part of the contract. In particular, `_id` must be a **string** because the React Router URL parameter is also a string.

## Lab sequence

| Day | Part | Approx. time | Outcome |
| --- | --- | ---: | --- |
| 1 | [Setup](./setup/README.md) | 30 min | A Django project starts and connects to PostgreSQL. |
| 1 | [The Data Layer](./day-one-data-layer/README.md) | 75 min | The Student model is migrated and serializes to the required JSON. |
| 2 | [Build the CRUD API](./day-two-crud-api/README.md) | 75 min | All five operations work in Postman. |
| 2 | [Connect the Students React Frontend](./connect-students-react-frontend/README.md) | 45 min | The complete browser CRUD flow works and persists. |

Use the [reference guide](./references/README.md) when you need a command, a framework translation, or help locating a problem.

