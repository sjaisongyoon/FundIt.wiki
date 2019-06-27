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
| vanity_url      | string    |                  |   
| websites        | string    |                  |   
| privacy         | boolean   | default true     |  

* `add_index :users, :email, unique: true`
* `add_index :users, :session_token, unique:true`