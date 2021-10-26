# **`WIP`**


# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
- `GET /api/users` - return the user information of displayed project
- `POST /api/users` - sign up

### `session`
- `POST /api/session` - login
- `DELETE /api/session` - log out

### `projects`
- `GET /api/projects` - returns relevant projects and for the project search feature
- `GET /api/projects/:id` - returns project
- `POST /api/projects` - creates a project
- `PATCH /api/project/:id` - edit a project
- `DELETE /api/projects/:id` - deletes a project

### `locations`
- `GET /api/locations` - returns locations for used in location search
- `GET /api/locations/:id` - returns location

### `categories`
- `GET /api/categories` - returns categories from category search
- `GET /api/categories/:id` - returns category

### `rewards`
- `GET /api/rewards` - category search
- `GET /api/rewards/:id` - returns reward
- `POST /api/rewards` - creates reward
- `PATCH /api/rewards/:id` - edits reward
- `DELETE /api/rewards/:id` - deletes reward

### `pledges`
- `GET /api/pledges/:id` - returns a pledge
- `POST /api/pledges` - creates pledges
- `DELETE /api/pledges/:id` - deletes pledges

### `faqs`
- `GET /api/faqs` - returns faqs information of displayed projects
- `GET /api/faqs/:id` - returns faqs
- `POST /api/faqs` - creates faqs
- `PATCH /api/faqs/:id` - edits faqs
- `DELETE /api/faqs/:id` - deletes faqs



