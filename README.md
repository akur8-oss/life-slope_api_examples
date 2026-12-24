# Slope API Examples
This repository contains examples of using the Slope API in different programming languages.

## Archived projections
The results of an archived projection are not available: it cannot be run or reported on until it is unarchived.
Before running or reporting on an existing projection, the examples check its `archivalStatus`. If it is archived, they
call `POST /api/v1/Projections/{projectionId}/Unarchive` and wait until the status is `Unarchived`, which can take from a
few minutes to a couple of hours. See `ensure_unarchived` (Python), `EnsureUnarchivedAsync` (C#) and `ensureUnarchived` (Java).
