## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `session`
* `POST /api/session` : Login User
* `DELETE /api/session` : Logout User
### `users`
* `POST /api/users` : Signup User
* `GET /api/users/:user_id` : User Profile Page
### `projects`
* `POST /api/projects` : Create New Project
* `GET /api/projects/:project_id` : Project Show Page
* `DELETE /api/projects` : Delete A Project
* `PATCH /api/projects/:project_id` : Update A Project
* `GET /api/projects/:project_id/edit` : Project Edit Page
### `rewards`
* `GET /api/projects/:project_id/rewards` : All Rewards Associated With The Project
### `backings`
* `GET /api/rewards/:reward_id/backings` : Can See All The Backings Associated With The Reward
### `categories`
* `GET /api/categories` : Shows All Categories
* `GET /api/categories/:category_id/projects` : Show All Projects That Share The Same Category Id


