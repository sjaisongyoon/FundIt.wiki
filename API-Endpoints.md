## API Endpoints
### Session
* `POST /api/session` : Login User
* `DELETE /api/session` : Logout User
### Users
* `POST /api/users` : Signup User
* `GET /api/users/:user_id` : User Profile Page
### Projects
* `POST /api/projects` : Create New Project
* `GET /api/projects/:project_id` : Project Show Page
* `DELETE /api/projects` : Delete A Project
* `PATCH /api/projects/:projectId` : Update A Project
* `GET /api/projects/:projectId/edit` : Project Edit Page
### Rewards
* `GET /api/projects/:projectId/rewards` : All Rewards Associated With The Project
### Backings
* `GET /api/rewards/:rewardId/backings` : Can See All The Backings Associated With The Reward
### Categories
* `GET /api/categories` : Shows All Categories
* `GET /api/categories/:categoryId/projects` : Show All Projects That Share The Same Category Id


