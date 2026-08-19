<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Day 1: The Data Layer</span>
</h1>

**Day 1 · Part 2**

## Goal

Build the Student model, apply its migration, and create a serializer that translates between Python/Django names and the exact JSON required by React.

No endpoint is required yet. By the end of Day 1, you should be able to prove the model and serializer work in the Django shell.

## Exercise 1: Define the Student model

Create one `Student` model in `api/models.py`.

| Field | Django field | Rules |
| --- | --- | --- |
| `name` | `CharField` | Required; maximum 100 characters |
| `favorite_food` | `CharField` | Required; maximum 100 characters |
| `favorite_emoji` | `CharField` | Required; maximum 20 characters |

Django automatically creates the primary key, so do not define your own `id` field.

Also add:

- `Meta.ordering` so students are returned alphabetically by name; and
- a `__str__` method that returns the student's name.

Start from this structure, but write the missing model code yourself:

```python
from django.db import models


class Student(models.Model):
    # Add the three fields.

    class Meta:
        # Add alphabetical ordering.
        pass

    def __str__(self):
        # Return a useful label.
        pass
```

Why use snake_case here? Python and Django convention uses names such as `favorite_food`. The existing JavaScript frontend uses camelCase such as `favoriteFood`. The serializer will translate between them.

## Exercise 2: Make and apply the migration

```bash
python manage.py makemigrations
python manage.py migrate
python manage.py showmigrations api
```

Read the generated migration, but do not edit it. Confirm that the `api` app has one migration marked with `[X]`.

Remember the repeatable workflow:

```plaintext
change model → makemigrations → migrate
```

## Exercise 3: Create one record with the ORM

Open the Django shell:

```bash
python manage.py shell
```

Import your model and create one sample student. Model code uses the snake_case field names:

```python
from api.models import Student

student = Student.objects.create(
    name="Aisha",
    favorite_food="Machboos",
    favorite_emoji="✨",
)

student
Student.objects.all()
```

Your `__str__` method should make the output readable. Exit with `exit()`.

## Exercise 4: Match the frontend's API shape

Create `api/serializers.py`. Your `StudentSerializer` must accept and return this JSON:

```json
{
  "_id": "1",
  "name": "Aisha",
  "favoriteFood": "Machboos",
  "favoriteEmoji": "✨"
}
```

The serializer performs three important translations:

| Django source | JSON field | Why |
| --- | --- | --- |
| `pk` | `_id` | The frontend was originally written for Mongo-style IDs. |
| `favorite_food` | `favoriteFood` | Python uses snake_case; JavaScript uses camelCase. |
| `favorite_emoji` | `favoriteEmoji` | Python uses snake_case; JavaScript uses camelCase. |

Use `serializers.ModelSerializer`. The ID must be a read-only `CharField` so Django's integer primary key is represented as a string.

```python
from rest_framework import serializers

from .models import Student


class StudentSerializer(serializers.ModelSerializer):
    _id = serializers.CharField(source="pk", read_only=True)
    favoriteFood = serializers.CharField(
        source="favorite_food",
        max_length=100,
    )
    # Add favoriteEmoji.

    class Meta:
        model = Student
        # List the four JSON field names in their required order.
```

`source` tells DRF which model attribute belongs to a serializer field. It works in both directions: incoming `favoriteFood` becomes `favorite_food`, and outgoing `favorite_food` becomes `favoriteFood`.

## Exercise 5: Prove the serializer shape

Open the shell again:

```bash
python manage.py shell
```

```python
from api.models import Student
from api.serializers import StudentSerializer

student = Student.objects.first()
serializer = StudentSerializer(student)
serializer.data
type(serializer.data["_id"])
```

Confirm all of the following:

- the keys are `_id`, `name`, `favoriteFood`, and `favoriteEmoji`;
- `_id` is a string;
- there are no snake_case keys in the JSON; and
- the sample values are present.

Now test validation without saving:

```python
bad_data = {
    "name": "Missing two fields",
}

serializer = StudentSerializer(data=bad_data)
serializer.is_valid()
serializer.errors
```

DRF should report that `favoriteFood` and `favoriteEmoji` are required.

## Day 1 stopping point

Stop here until the Day 2 lessons have covered views, URLs, CRUD operations, and connecting React.

Before leaving, run:

```bash
python manage.py check
git status
git add .
git commit -m "Add Student model and serializer"
git push
```
