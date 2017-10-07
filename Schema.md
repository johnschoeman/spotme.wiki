## MVP Schema

### Users

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| name         | string       | not null |
| session_token |  string | not null |
| avatar_url | string | not null |

* has many: spots
* has_many: cars
* has_many: photos
* has_many: reservations


### Spots

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key |
| address_id | integer | |
| lat | float | not null |
| long | float | not null |
| 

* has many: tags through: taggings

### SpotTaggings

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| spot_id | integer | not null |
| spot_tagging_id | integer | not null |

### SpotTags

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| body | string | not null |

### Photos

### Cars


## Bonus Schema

### Collection

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| user_id | integer | not null |
| collection_name | integer | not null |

* has_many products
* belongs to user

### Collections ( Join Table )

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| product_id   | integer    | not null |
| collection_id | integer | not null |

### Upvote - polymorphic (products, comments)

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| user_id | integer | not null |
| upvotable_id | integer | not null |
| upvotable_type | string | not null, inclusion |

* [user_id, upvotable_id, upvotable_type] uniqueness
* belongs to user
* belongs to upvotable

### Tag (topic)
| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| title | string | not null |
| post_id | integer | not null |

[title, post_id] uniqueness
has many products

### Tags (join table)
| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| post_id | string | not null |
| tag_id | integer | not null |

### Follow (polymorphic joins table?  users can follow other users/topics/collections)

| Column Name  | Data Type    | Details      |
| ------------ | ------------ | ------------ |
| id           | integer      | not null, primary key  |
| followable_id | integer | not null |
| followable_type | string | not null |
| follower_id | integer | not null |