# Backend Routes

## HTML

## API Endpoints

### **`users`**

* `GET /api/users` - returns user information for listing
* `POST /api/users` - create / sign up user

### **`session`**

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`listings`**

* `GET /api/listings` - return all relevant listings
* `POST /api/listings` - create listing
* `GET /api/listing/:id` - returns single listing
* `PATCH /api/listing/:id` - edit listing
* `DELETE /api/listing/:id` - remove listing