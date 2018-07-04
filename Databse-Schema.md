# Database Schema

|Colum name| data type | details             |
|----------|-----------|---------------------|
| Id|integer| not null,primary key |
| username | string|not null, indexed|
|email |string |not null, indexed, uniq|
|img_url|string|notNull|
|password_digest | string | not null, indexed, unique|
|timestamp | datetime| not null|