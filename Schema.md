# Database Schema

## `users`
| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| `id`              | int       | primary key      |
| `name`            | str    | not null         |
| `email`           | str    | unique, not null |
| `password_digest` | str    | not null         |
| `session_token`   | str    | unique, not null |
| `biography`       | text      |                  |  
| `location`        | str    |                  | 
| `time_zone`       | datetime? |                  |   
| `privacy`         | boolean   | default true     |  

* `add_index :users, :email, unique: true`
* `add_index :users, :session_token, unique:true`
* `has_many :backed_projects, through backings`
* `has_many :created_projects`


## `projects`
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| `title`       | str    | unique, not null |
| `description` | str    | not null         |
| `author_id`   | int       | foreign key      |
| `amt_pledged` | int       | not null         |
| `pledge_goal` | int       | not null         |
| `end_date`    | date      | not null         |
| `category_id`    | int    | foreign key         |
| `location`    | str    | not null         |
| `campaign`    | text      | not null         |

* `add_index :projects, :title, unique: true`
* `add_index :projects, :author_id`
* `has_many :rewards`
* `belongs_to :user`
* `belongs_to: category`
* `has_many :backers, through :rewards`


## `rewards`
| Column Name   | Data Type | Details     |
|---------------|-----------|-------------|
| `id`            | int   | primary key |
| `project_id`    | int   | foreign key |
| `title`         | str    | not null    |
| `description`   | text      | not null    |
| `delivery_date` | date      | not null    |
| `ship_loc`      | str    | not null    |
| `pledge_amt` | int | not null

* `has_many :backers`

## `backings`

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| `id`          | int   | primary key |
| `backer_id`   | int   | foreign key |
| `reward_id`   | int   | foreign key |

* Joins table for user and reward. Can get project association through reward
* `add_index :backings, :backer_id`
* `add_index :backings, [reward_id, backer_id]`, unique: true
* `belongs_to :user`
* `belongs_to :reward`

## `categories`

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| `id`          | int   | primary key |
| `category_name`   | str   | not null |