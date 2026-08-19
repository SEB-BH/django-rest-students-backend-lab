<h1>
  <span class="headline">Django REST Students Backend Lab</span>
  <span class="subhead">Release Notes</span>
</h1>

## Version 1.0

### Additions

- Two-day lab sequence aligned with the Django REST Hoot Backend lesson.
- Day 1 stopping point after PostgreSQL setup, models, migrations, and serializers.
- Day 2 public CRUD API and Students React Frontend integration.
- Student-facing setup, exercises, reference guide, submission requirements, Canvas pages, curriculum configuration, and instructor materials.

### Design decisions

- Uses function-based DRF views and explicit method branches.
- Omits JWT, users, ownership, and permissions.
- Preserves the supplied frontend's Mongo-style string `_id` and camelCase fields through serializer mappings.
- Uses URL patterns without trailing slashes and returns JSON after delete to match the frontend service behavior.

