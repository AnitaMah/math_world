# Schools: verification and staff management


```
register school (any logged-in user)  ──►  status = pending, registrant = school admin
                     │
      platform admin (superuser) verifies in Django admin
                     ▼
status = verified  ──►  school admin adds / removes its teachers on its own
                     │
      admin revokes verification  ──►  rights are lost immediately (checked live)
```

Data model (`schools/models.py` – its own Django app, since schools/classes have no foreign key
into the curriculum catalog at all):

- `School` – name, country (`UA` / `DE`), official number (unique per country), status
  (`pending` / `verified` / `rejected`), who verified it and when.
  A database **check constraint** guarantees that a verified school always has a verification date.
- `SchoolMembership` – user ↔ school with role `school_admin` or `teacher`, who added them;
  unique per (school, user).

Business rules live in one place, `schools/services.py`, and are used by both the admin and the API:

| Action | Who |
|---|---|
| Register a school | any logged-in user |
| Verify / reject / revoke | platform admin only |
| Add / remove teachers | admin of a **verified** school, or platform admin |
| Remove a school admin | platform admin only |

API:

```
GET    /api/schools/mine/                  my schools, role, can_manage_staff
POST   /api/schools/                       {"name", "country", "official_number", "city"} → 201 pending
GET    /api/schools/<id>/staff/            staff list (members of the school only)
POST   /api/schools/<id>/staff/            {"username"} → 201 | 403 not verified | 409 already member
DELETE /api/schools/<id>/staff/<user_id>/  → 204
```
