# Database Schema


### Users
|Colum name| data type | details             |
|----------|-----------|---------------------|
| `Id`|integer| not null,primary key |
| `username` | string|not null, indexed, uniqe|
|`email` |string |not null, indexed, uniqe|
|`password_digest` | string | not null, indexed, unique|
|`timestamp` | datetime| not null|

### Posts 
|column name|data tpe|details |
|-----------|--------|--------|
|`id` | integer | not null, primary key
|`rating` | integer | not null |
|`body` | text | not null, |
|`author_id` | integer | not null, indexed, foreign key |
|`drink_Id` | integer | not null, indexed foreign key |
|`location`| string |  default null|
|`timestamp` | datetime | not null |



### Drinks
|column name |data type |details |
|------------|----------|--------|
|`id` | integer |not null, primary key|
|`bottle` | string | not null, indexed, unique|
| `post_id`| integer | not_null | 
|`timestamp` | datetime | not null |

### Joins table
|column name |data type |details |
|------------|----------|--------|
|`id` | integer |not null, primary key|
|`type`| string |not null|
|`region` | string | not null |
| `post_id` | integer | not_null foreign key|
| `timestamp` | datetime | not null |