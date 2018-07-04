# Database Schema


### Users
|Colum name| data type | details             |
|----------|-----------|---------------------|
| Id|integer| not null,primary key |
| username | string|not null, indexed|
|email |string |not null, indexed, uniq|
|img_url|string|notNull|
|password_digest | string | not null, indexed, unique|
|timestamp | datetime| not null|

### Posts 
|column name|data tpe|details |
|-----------|--------|--------|
|id | integer | not null, primary key
|body | text | not null, |
|author_id | integer | not null, indexed, foreign key |
|drink_Id | integer | not null |
|timestamp | datetime | not null |


### Drinks
|column name |data type |details |
|------------|----------|--------|
|id | integer |not null, primary key|
|Scotch | string | not null, indexed, unique|
|type| string |not null|
|region | string | not null |
|timestamp | datetime | not null |