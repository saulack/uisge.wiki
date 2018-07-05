# Database Schema


### Users
|Colum name| data type | details             |
|----------|-----------|---------------------|
| `Id`|integer| not null,primary key |
| `username` | string|not null, indexed, uniqe|
|`email` |string |not null, indexed, uniqe|
|`img_url` |string| default image|
|`password_digest` | string | not null, indexed, unique|
|`timestamp` | datetime| not null|

### Posts 
|column name|data tpe|details |
|-----------|--------|--------|
|`id` | integer | not null, primary key
|`body` | text | not null, |
|`author_id` | integer | not null, indexed, foreign key |
|`drink_Id` | integer | not null, indexed foreign key |
|`image_url`|string| default image|
|`location`| string |  default null|
|`timestamp` | datetime | not null |



### Drinks
|column name |data type |details |
|------------|----------|--------|
|`id` | integer |not null, primary key|
|`bottle` | string | not null, indexed, unique|
|`type`| string |not null|
|`region` | string | not null |
|`timestamp` | datetime | not null |

### Ratings joins table
|column name |data type |details |
|------------|----------|--------|
|`id` |integer | not null primary key|
|`rating` | integer | not null |
|`user_id`| integer | not null foreign key, indexed|
|`post_id` | integer | not null, foreign key, indexed|
|`drink_id`| integer | not null, foreign key, indexed|
| `timestamps`| datetime| not null|