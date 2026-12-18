# GitHub diff hunk header repro

Minimal reproduction of a GitHub diff hunk header issue for Python.

`models.py` defines a Django model `Order` that has a nested class `Status`, followed by
the model's fields. The open pull request adds a field at the end of `Order`.

**Expected:** the hunk header shows the enclosing class, `class Order(models.Model):`.

**Actual:** the hunk header shows `class Status(models.TextChoices):`. That's a sibling
nested class which ended before the changed line, not the class that contains it.
