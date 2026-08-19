<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Instructor Solution</span>
</h1>

This reference contains the essential completed files. It is intended for instructor checkpoints and recovery, not as starter code for students.

## `requirements.txt`

```plaintext
Django>=5.2,<5.3
djangorestframework>=3.16,<4
django-cors-headers>=4,<5
psycopg[binary]>=3.2,<4
python-dotenv>=1,<2
```

## `api/models.py`

```python
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    favorite_food = models.CharField(max_length=100)
    favorite_emoji = models.CharField(max_length=20)

    class Meta:
        ordering = ["name"]

    def __str__(self):
        return self.name
```

## `api/serializers.py`

```python
from rest_framework import serializers

from .models import Student


class StudentSerializer(serializers.ModelSerializer):
    _id = serializers.CharField(source="pk", read_only=True)
    favoriteFood = serializers.CharField(
        source="favorite_food",
        max_length=100,
    )
    favoriteEmoji = serializers.CharField(
        source="favorite_emoji",
        max_length=20,
    )

    class Meta:
        model = Student
        fields = ["_id", "name", "favoriteFood", "favoriteEmoji"]
```

## `api/views.py`

```python
from django.shortcuts import get_object_or_404
from rest_framework import status
from rest_framework.decorators import api_view
from rest_framework.response import Response

from .models import Student
from .serializers import StudentSerializer


@api_view(["GET", "POST"])
def student_list_create(request):
    if request.method == "GET":
        students = Student.objects.all()
        serializer = StudentSerializer(students, many=True)
        return Response(serializer.data)

    serializer = StudentSerializer(data=request.data)

    if serializer.is_valid():
        serializer.save()
        return Response(serializer.data, status=status.HTTP_201_CREATED)

    return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)


@api_view(["GET", "PUT", "DELETE"])
def student_detail(request, student_id):
    student = get_object_or_404(Student, pk=student_id)

    if request.method == "GET":
        serializer = StudentSerializer(student)
        return Response(serializer.data)

    if request.method == "PUT":
        serializer = StudentSerializer(student, data=request.data)

        if serializer.is_valid():
            serializer.save()
            return Response(serializer.data)

        return Response(serializer.errors, status=status.HTTP_400_BAD_REQUEST)

    deleted_id = str(student.pk)
    student.delete()
    return Response(
        {"message": "Student deleted.", "_id": deleted_id}
    )
```

## `api/urls.py`

```python
from django.urls import path

from . import views


urlpatterns = [
    path("students", views.student_list_create, name="student-list-create"),
    path(
        "students/<int:student_id>",
        views.student_detail,
        name="student-detail",
    ),
]
```

## `student_api/urls.py`

```python
from django.contrib import admin
from django.urls import include, path


urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("api.urls")),
]
```

## Important `student_api/settings.py` changes

At the top:

```python
import os
from pathlib import Path

from dotenv import load_dotenv


BASE_DIR = Path(__file__).resolve().parent.parent
load_dotenv(BASE_DIR / ".env")
```

Read the secret key:

```python
SECRET_KEY = os.getenv(
    "SECRET_KEY",
    "django-insecure-classroom-only-not-for-production-12345",
)
```

Register the app and packages:

```python
INSTALLED_APPS = [
    # Keep Django's generated apps.
    "corsheaders",
    "rest_framework",
    "api",
]
```

Place CORS middleware before common middleware:

```python
MIDDLEWARE = [
    "corsheaders.middleware.CorsMiddleware",
    "django.middleware.security.SecurityMiddleware",
    "django.contrib.sessions.middleware.SessionMiddleware",
    "django.middleware.common.CommonMiddleware",
    # Keep the remaining generated middleware.
]
```

Configure PostgreSQL:

```python
DATABASES = {
    "default": {
        "ENGINE": os.getenv(
            "DATABASE_ENGINE",
            "django.db.backends.postgresql",
        ),
        "NAME": os.getenv("DATABASE_NAME", "students_api"),
        "USER": os.getenv("DATABASE_USER", ""),
        "PASSWORD": os.getenv("DATABASE_PASSWORD", ""),
        "HOST": os.getenv("DATABASE_HOST", "localhost"),
        "PORT": os.getenv("DATABASE_PORT", "5432"),
    }
}
```

Allow Vite during development:

```python
CORS_ALLOWED_ORIGINS = [
    "http://localhost:5173",
    "http://127.0.0.1:5173",
]
```

Do not add a `REST_FRAMEWORK` setting that requires authentication.

## Optional admin registration

```python
from django.contrib import admin

from .models import Student


@admin.register(Student)
class StudentAdmin(admin.ModelAdmin):
    list_display = ["name", "favorite_food", "favorite_emoji"]
```

