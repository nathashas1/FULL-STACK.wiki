## `users`
column name            | data type | details
-----------------------|-----------|-----------------------
`id `                  | integer   | not null, primary key
`username  `           | string    | not null, indexed, unique
`password_digest`      | string    | not null
`session_token`        | string    | not null, indexed, unique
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
`user_id `          | integer   | not null, indexed, unique
`task_category_id`  | integer   | not null, indexed, unique
`contact`           | string    | not null
`title`             | string    | not null
`hourly_rate`       | integer   | not null
`city`              | string    | not null
`description`       | string    | not null
`created_at`        | datetime  | not null
`updated_at`        | datetime  | not null
--- 


## `task`
column name       | data type | details
------------------|-----------|-----------------------
`id`              | integer   | not null, primary key
`tasker_id`       | integer   | not null, indexed, unique
`user_id`         | integer   | not null, indexed, unique
`task_category_id`| integer   | not null, indexed, unique
`task_location `  | string    | not null
`date_and_time`   | date      | not null
`details`         | string    | not null
`vehicle`         | string    | not null
`created_at`      | datetime  | not null
`updated_at`      | datetime  | not null
--- 
