# ✅ Validation

`Add` and `AddItem` check the URL and the priority on every call. Priority must be from 0.0 through 1.0. An invalid URL or priority returns an error and the item is not stored.

`NewWithOptions` can set `MaxURLs`. Adding past that limit returns an error.

There is no separate `validate: true` switch. The checks always run.
