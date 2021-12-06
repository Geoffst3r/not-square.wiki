![image](https://github.com/Geoffst3r/not-square/blob/main/images/database-schema.PNG)
## `Users`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userName | string | not null, unique, max character length: 30 |
| email | string | not null, unique, max character length: 256 |
| hashedPassword | string | not null, binary string |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

## `Events`
| column name | data type | details
| --- | --- | --- |
| id | integer | not null, primary key|
| time | datetime | not null |
| title | string | not null, max character length: 255 |
| body | text | not null |
| userId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `userId` references `users` table

## `RSVPs`
| column name | data type | details |
| --- | --- | --- |
| id | integer | not null, primary key |
| userId | integer | not null, foreign key |
| eventId | integer | not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `userId` references `users` table
* `eventId` references `events` table
