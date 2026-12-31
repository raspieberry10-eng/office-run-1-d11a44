# APIs of this project

Base address: https://zealous-scorpion-137.convex.site

- `GET /api/office-run-1-d11a44/services` list (public)
- `GET /api/office-run-1-d11a44/stylists` list (public)
- `POST /api/office-run-1-d11a44/appointments` send, fields: client_name*, phone*, service*, stylist*, date*, time*, email
- `POST /apimanage/office-run-1-d11a44` admin: list, add, edit, delete, status (needs the admin password)

The database and the code that serves these APIs are the office's API engine (Convex).
