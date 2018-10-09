## `users`
column name            | data type | details
-----------------------|-----------|-----------------------
`id `                  | integer   | not null, primary key
`username  `           | string    | not null, indexed, unique
`password_digest`      | string    | not null
`session_token`        | string    | not null
`email`                | string    | not null
`created_at`           | datetime  | not null
`updated_at`           | datetime  | not null
--- 

## `task_category`
column name       | data type | details
------------------|-----------|-----------------------
`id `             | integer   | not null, primary key
`name `           | string    | not null, indexed, unique
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null
--- 

## `taskers`
column name         | data type | details
--------------------|-----------|-----------------------
`id`                | integer   | not null, primary key
`user_id `          | integer   | not null
`review_id`         | integer   | not null
`task_category_id`  | integer   | not null
`contact`           | string    | not null
`likes `            | integer   | not null
`completed_tasks`   | integer   | not null
`help_text`         | string    | not null
`availability`      | string    | not null
`hourly_rate`       | integer   | not null
`location`          | string    | not null
`about_me`          | string    | not null
`created_at`        | datetime  | not null
`updated_at`        | datetime  | not null
--- 


## `assigned_tasker`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`tasker_id`     | integer   | not null
`task_location `| string    | not null
`date_and_time` | date      | not null
`description`   | string    | not null
`vehicle`       | string    | not null
`created_at`    | datetime  | not null
`updated_at`    | datetime  | not null
--- 

## `review`
column name     | data type | details
----------------|-----------|-----------------------
`id`            | integer   | not null, primary key
`user_id`       | integer   | not null
`review `       | string    | not null
`date`          | date      | not null
`created_at`    | datetime  | not null
`updated_at`    | datetime  | not null

--- 
