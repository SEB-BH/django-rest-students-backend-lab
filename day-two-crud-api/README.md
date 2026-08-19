<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Day 2: Build the CRUD API</span>
</h1>

**Day 2 · Part 1**

## Goal

Use function-based DRF views and two URL patterns to support all five CRUD operations. Test each endpoint directly before connecting React.

The views for this lab are deliberately explicit. Framework shortcuts such as viewsets and routers are useful later, but writing the method branches yourself reinforces where each request is handled.

## Plan the routes

| URL pattern | Allowed methods | View responsibility |
| --- | --- | --- |
| `/students` | `GET`, `POST` | List every student or create one |
| `/students/<int:student_id>` | `GET`, `PUT`, `DELETE` | Retrieve, update, or delete one student |

Use paths without a trailing slash because the supplied frontend requests `/students` and `/students/:studentId` exactly.

## Exercise 1: Build the list/create view

Open `api/views.py` and add the imports needed for:

- `get_object_or_404`;
- DRF's `status`, `api_view`, `Response`;
- your `Student` model; and
- your `StudentSerializer`.

Then create a function named `student_list_create` that accepts `GET` and `POST`.

Use this structure as a guide, but complete the request logic yourself:

```python
@api_view(["GET", "POST"])
def student_list_create(request):
    if request.method == "GET":
        # 1. Query all Student records.
        # 2. Serialize the collection with many=True.
        # 3. Return the serializer data.
        pass

    # 1. Build a serializer with data=request.data.
    # 2. Validate it.
    # 3. Save and return the new object with 201 Created.
    # 4. Return validation errors with 400 Bad Request.
```

Why `many=True`? The `GET` branch serializes a collection. The `POST` branch handles one incoming object, so it must not use `many=True`.

## Exercise 2: Build the detail view

Create a second function named `student_detail` that accepts `GET`, `PUT`, and `DELETE` and receives `student_id` from the URL.

```python
@api_view(["GET", "PUT", "DELETE"])
def student_detail(request, student_id):
    # Find the student or return 404.

    if request.method == "GET":
        # Serialize and return one student.
        pass

    if request.method == "PUT":
        # Validate request.data against the existing instance.
        # Return the updated object or validation errors.
        pass

    # Save the ID as a string, delete the instance, and return JSON.
```

Important details:

- Use `get_object_or_404(Student, pk=student_id)` rather than writing a manual `try`/`except` for this lab.
- For update, pass both the existing instance and `data=request.data` to the serializer. Otherwise `.save()` will create a second student.
- A valid `PUT` request contains all three editable fields.
- Before deleting, save the ID as a string because the model instance will no longer exist afterward.
- Return a JSON object after deletion. The frontend calls `res.json()` even after `DELETE`, so an empty `204 No Content` response would cause a frontend error.

Use this delete response shape:

```json
{
  "message": "Student deleted.",
  "_id": "3"
}
```

## Exercise 3: Configure URLs

Create `api/urls.py` and map both paths to their views. Then include the app URLs from `student_api/urls.py`.

You should be able to explain the request path:

```plaintext
student_api/urls.py → api/urls.py → api/views.py
```

Do not add `/api` before the routes unless you also change the frontend base URL. For this lab, the final URLs should begin directly with `/students`.

## Exercise 4: Test the complete API directly

Start Django:

```bash
python manage.py runserver
```

Use Postman to complete this cycle in order.

### 1. List

```plaintext
GET http://localhost:8000/students
```

Expected: `200 OK` and an array. Your Day 1 sample student should be present.

### 2. Create

```plaintext
POST http://localhost:8000/students
```

Select **Body → raw → JSON** and send:

```json
{
  "name": "Yusuf",
  "favoriteFood": "Biryani",
  "favoriteEmoji": "🚀"
}
```

Expected: `201 Created` and the new student object. Copy its `_id`.

### 3. Show

```plaintext
GET http://localhost:8000/students/2
```

Replace `2` with the copied ID. Expected: `200 OK` and one student object.

### 4. Update

```plaintext
PUT http://localhost:8000/students/2
```

```json
{
  "name": "Yusuf",
  "favoriteFood": "Shawarma",
  "favoriteEmoji": "🚀"
}
```

Expected: `200 OK` and the updated student object with the same `_id`.

### 5. Delete

```plaintext
DELETE http://localhost:8000/students/2
```

Expected: `200 OK` and the JSON confirmation object. A second delete of the same ID should return `404 Not Found`.

### 6. Prove validation

Send a `POST /students` request that is missing `favoriteEmoji`. Expected: `400 Bad Request` and serializer errors. Confirm that no incomplete row was created.
