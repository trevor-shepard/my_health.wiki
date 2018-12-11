# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
## **`users`**
* GET /api/users - returns the user information of appointments, demographics

## **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## **`providers`**
* `GET /api/providers` - providers index
* `GET /api/providers/:id` - provider show

## **`appointments`**
* `GET /api/appointments` - appointment index
* `GET /api/appointments/:id` - appointment show
* `PATCH /api/appointments/:id` - appointment create
* `DELETE /api/appointments/:id` - appointment destroy

## **`prescriptions`**
* `GET /api/prescriptions` - prescriptions index
* `GET /api/prescriptions/:id` - prescriptions show
* `POST /api/prescriptions` - prescriptions create





