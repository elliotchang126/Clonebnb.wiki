# Postgres Database Schema

## ```users```

| Column Name           | Data Type | Details                   |
|-----------------------|:---------:|---------------------------|
| ```id```              |   bigint  | not null, primary key     |
| ```email```           |   string  | not null, indexed, unique |
| ```first_name```      |   string  | not null                  |
| ```last_name```       |   string  | not null                  |
| ```password_digest``` |   string  | not null                  |
| ```session_token```   |   string  | not null, indexed, unique |
| ```created_at```      |  datetime | not null                  |
| ```updated_at```      |  datetime | not null                  |

- index on ```email, unique: true```
- index on ```session_token, unique: true```
- ```has_many :reservations```
- ```has_many :reviews```

## ```locations```

| Column Name       | Data Type | Details                        |
|-------------------|:---------:|--------------------------------|
| ```id```          |   bigint  | not null, primary key          |
| ```user_id```     |   bigint  | not null, indexed, foreign key |
| ```type```        |   string  | not null                       |
| ```address```     |   string  | not null                       |
| ```city```        |   string  | not null                       |
| ```state```       |   string  | not null                       |
| ```country```     |   string  | not null                       |
| ```zip_code```    |   string  | not null                       |
| ```title```       |   string  | not null                       |
| ```description``` |   string  | not null                       |
| ```bedrooms```    |  integer  | not null                       |
| ```bathrooms```   |  integer  | not null                       |
| ```longitude```   |   float   | not null                       |
| ```latitude```    |   float   | not null                       |
| ```created_at```  |  datetime | not null                       |
| ```updated_at```  |  datetime | not null                       |

- ```user_id``` references ```users```
- some unique index for ```address``` & ```city```
- ```belongs_to :user```
- ```has_many :reservations```
- ```has_many :reviews```

## ```reservations```

| Column Name      | Data Type | Details                        |
|------------------|:---------:|--------------------------------|
| ```id```         |   bigint  | not null, primary key          |
| ```listing_id``` |   bigint  | not null, indexed, foreign key |
| ```user_id```    |   bigint  | not null, indexed, foreign key |
| ```num_guests``` |  integer  | not null                       |
| ```price```      |   float   | not null                       |
| ```start_date``` |    date   | not null                       |
| ```end_date```   |    date   | not null                       |
| ```created_at``` |  datetime | not null                       |
| ```updated_at``` |  datetime | not null                       |

- ```listing_id``` references ```locations```
- ```user_id``` references ```users```
- ```belongs_to :listing```
- ```belongs_to :user```

## ```reviews```

| Column Name         | Data Type | Details                        |
|---------------------|:---------:|--------------------------------|
| ```id```            |   bigint  | not null, primary key          |
| ```listing_id```    |   bigint  | not null, indexed, foreign key |
| ```user_id```       |   bigint  | not null, indexed, foreign key |
| ```rating```        |   float   | not null                       |
| ```cleanliness```   |  integer  | not null                       |
| ```communication``` |  integer  | not null                       |
| ```check_in```      |  integer  | not null                       |
| ```accuracy```      |  integer  | not null                       |
| ```location```      |  integer  | not null                       |
| ```value```         |  integer  | not null                       |
| ```body```          |    text   | not null                       |
| ```created_at```    |  datetime | not null                       |
| ```updated_at```    |  datetime | not null                       |

- ```listing_id``` references ```locations```
- ```user_id``` references ```users```
- ```belongs_to :location```
- ```belongs_to :user```
- ```rating``` is an aggregate of ```cleanliness```, ```communication```, ```check_in```, ```accuracy```, ```location``` and ```value```

