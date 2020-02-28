[Home](https://github.com/ChrisThompsonTX/Tappd/wiki) | [Schema](https://github.com/ChrisThompsonTX/Tappd/wiki/Schema) | [Sample State](https://github.com/ChrisThompsonTX/Tappd/wiki/Sample-State) | [MVP list](https://github.com/ChrisThompsonTX/Tappd/wiki/MVP-List)

***

# Database Schema


## ```Users```

| **column name **| **data type** | **details**           |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
* index on ```username```, ```unique: true```
* index on ```email```, ```unique:true```
* index on ```session_token```, ```unique: true```

## ```Check-ins/ Reviews```

| **column name** | **data type** | **details**               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```rating```      | integer   | not null              |
| ```body```        | string    | not null              |
| ```location```    | string    | not null              |
| ```beer_id```     | string    | not null              |
| ```author_id```   | integer   | not null, indexed     |

* author_id references users
* index on :author_id, unique: true
* active storage association for images of beers/ breweries

## ```Breweries/Bars```

| **column name **      | **data type** | **details **                  |
|-------------------|-----------|---------------------------|
| ```id```                | integer   | not null, primary key     |
| ```name```              | string    | not null, indexed, unique |
| ```address```           | string    | not null, indexed         |
| ```city```              | string    | not null, indexed         |
| ```state```             | string    | not null, indexed         |
| ```country```           | string    | not null, indexed         |
| ```zip_code```          | string    | not null, indexed         |
| ```phone_number```      | string    | not null, indexed         |
| ```distribution```      | string    | not null                  |
| ```total_check-ins```   | integer   | not null                  |
| ```unique_check-ins```  | integer   | not null                  |
| ```monthly_check-ins``` | integer   | not null                  |
| ```rating```            | integer   | not null                  |
| ```number_of_ratings``` | integer   | not null                  |
| ```number_of_beers```   | integer   | not null                  |
| ```managed```           | boolean   | not null                  |
| ```description```       | string    | not null                  |
| ```instagram```         | string    |                           |
| ```twitter```           | string    |                           |
| ```facebook```          | string    |                           |
| ```website```           | string    |                           |

* ```hours_id``` references business hours joins table

## ```Beers```

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| ```id```                | integer   | not null, primary key     |
| ```name```              | string    | not null, indexed, unique |
| ```brewery_id```        | integer   | not null                  |
| ```style```             | string    | not null                  |
| ```total_checkins```    | integer   | not null                  |
| ```unique_checkins```   | integer   | not null                  |
| ```monthly_checkins```  | integer   | not null                  |
| ```rating```            | integer   | not null                  |
| ```number_of_ratings``` | integer   | not null                  |
| ```description```       | string    | not null                  |
| ```abv```               | integer   | not null                  |
| ```ibu```               | integer   | not null                  |

* ```brewery_id``` references breweries/bars id

## ```Friends```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null, indexed              |
| ```user_id```     | integer   | not null, indexed              |

* ```user_id``` references Users id

## ```Brewery/Bar Likes```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null                       |
| ```business_id``` | integer   | not null                       |

* ```user_id``` references Users id
* ```business_id``` references breweries id

## ```Beer Likes```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null                       |
| ```beer_id```     | integer   | not null                       |

## ```Images```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```img_id```      | integer   | not null                       |
| ```author_id```   | integer   | not null                       |
| ```business_id``` | integer   | not null                       |
| ```beer_id```     | integer   | not null                       |

## ```Hours```

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```location_id``` | integer   | not null, indexed, primary key |
| ```day```         | integer   | not null                       |
| ```start```       | integer   | not null                       |
| ```end```         | integer   | not null                       |

* ```location_id``` references the brewery/bar id