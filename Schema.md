# Database Schema

## Users
| Column Name     | Data Type | Details          |
|-----------------|-----------|------------------|
| id              | int       | primary key      |
| name            | string    | not null         |
| email           | string    | unique, not null |
| password_digest | string    | not null         |
| session_token   | string    | unique, not null |
| biography       | text      |                  |  
| location        | string    |                  | 
| time_zone       | datetime? |                  |   
| privacy         | boolean   | default true     |  

* `add_index :users, :email, unique: true`
* `add_index :users, :session_token, unique:true`
* `has_many :backed_projects, through backings`
* `has_many :created_projects`


## Projects
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| title       | string    | unique, not null |
| description | string    | not null         |
| author_id   | int       | foreign key      |
| amt_pledged | int       | not null         |
| pledge_goal | int       | not null         |
| end_date    | date      | not null         |
| category    | string    | not null         |
| location    | string    | not null         |
| campaign    | text      | not null         |

* `add_index :projects, :title, unique: true`
* `add_index :projects, :author_id`
* `has_many :rewards`
* `belongs_to :user`
* `has_many :backers, through :rewards`


## Rewards
| Column Name   | Data Type | Details     |
|---------------|-----------|-------------|
| id            | integer   | primary key |
| project_id    | integer   | foreign key |
| title         | string    | not null    |
| description   | text      | not null    |
| delivery_date | date      | not null    |
| ship_loc      | string    | not null    |
| pledge_amt | int | not null

* `has_many :backers`

## Backings

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | integer   | primary key |
| backer_id   | integer   | foreign key |
| reward_id   | integer   | foreign key |

* Joins table for user and reward. Can get project association through reward
* `add_index :backings, :backer_id`
* `add_index :backings, [reward_id, backer_id]`
* `belongs_to :user`
* `belongs_to :reward`

## Category

| Column Name | Data Type | Details     |
|-------------|-----------|-------------|
| id          | integer   | primary key |
| category_name   | string   | not null |