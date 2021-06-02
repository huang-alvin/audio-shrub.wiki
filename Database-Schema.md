![](https://i.gyazo.com/39da696be19f54c69b9ea98377fe84a4.png)

## ```Users```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
|email        | string      | not null, indexed, unique|
|hashedPW     | string      | not null |
|created_at   | datetime    | not null |
* User < Music Posts ```One-Many```
* User < Merchandise ```One-Many```

## ```Music Posts```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
| userId      | integer    | not null
| title       | string     | not null
| description | string     | not null
| price       | integer    | not null
* Music Post < Songs ```One-Many```

## ```Merchandise```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
| userId      | integer    | not null
| title       | string     | not null
| description | string     | not null
| price       | integer    | not null
|musicPostId  | integer    |

## ```Songs```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
| title       | string     | not null
| url | string     | not null
| musicPostId      | integer    | not null

## ```My_Collection```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
| userId      | integer    | not null
|merchId      | string     | 
|musicPostId  | integer    |
* User - My_Collection ```One-Many```

## ```Categories```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
|type     | string     | not null
|userId  | integer    |

## ```Tags```
| Column Name |  Data Type  |   Details   |
| ----------- | ----------- | ----------- |
| id          | integer    | not null, primary key|
|categoryId   | integer    | not null
|musicPostId  | integer    | not null
* joins Categories and Music_Posts ```Many-Many```
