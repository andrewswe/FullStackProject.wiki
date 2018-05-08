## Users
| column name        | data type     | details               | 
| -----------        | ------------  | --------------------- |
| id                 | integer       | not null, primary key |
| email              | string        | not null              | 
| username           | string        | not null, indexed     |
| password_digest    | string        | not null              | 
| main_img_url       | string        | not null              | 
| session_token      | string        | not null, unique, ind | 
| hosting_status     | boolean       | not null              |
| spot_id            | boolean       | not null              |
| created_at         | datetime      | not null              |
| updated_at         | datetime      | not null              |         

## Spots 
| column name        | data type     | details               | 
| -----------        | ------------  | --------------------- |
| host_id            | integer       | not null              | 
| surfer_id          | integer       | not null              |
| created_at         | datetime      | not null              |
| updated_at         | datetime      | not null              | 

## Bookings 
| column name        | data type     | details               | 
| -----------        | ------------  | --------------------- |
| host_id            | integer       | not null              | 
| surfer_id          | integer       | not null              |
| created_at         | datetime      | not null              |
| updated_at         | datetime      | not null              | 

## Events
| column name        | data type     | details               | 
| -----------        | ------------  | --------------------- |
| creator_id         | integer       | not null              | 
| event_description  | text          | not null              | 
| attendee_id        | integer       | not null, unique      |
| created_at         | datetime      | not null              |
| updated_at         | datetime      | not null              | 


## Reviews
| column name        | data type     | details               | 
| -----------        | ------------  | --------------------- |
| host_id            | integer       | not null              | 
| reviewer_id        | integer       | not null, unique      | 
| review             | text          | not null              |
| created_at         | datetime      | not null              |
| updated_at         | datetime      | not null              | 
 