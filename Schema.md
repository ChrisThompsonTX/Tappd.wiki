[Home](https://github.com/ChrisThompsonTX/Tappd/wiki) | [Schema](https://github.com/ChrisThompsonTX/Tappd/wiki/Schema) | [Sample State](https://github.com/ChrisThompsonTX/Tappd/wiki/Sample-State) | [MVP list](https://github.com/ChrisThompsonTX/Tappd/wiki/MVP-List) | [Frontend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Frontend-Routes) | [Backend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Backend-Routes)

***

## ```users```

| **column name **| **data type** | **details**           |
|-----------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed, unique |
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null                  |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
* index on ```username```, ```unique: true```
* index on ```email```, ```unique:true```
* index on ```session_token```, ```unique: true```

## ```reviews```

| **column name** | **data type** | **details**               |
|-------------|-----------|-----------------------|
| ```id```          | integer   | not null, primary key |
| ```rating```      | integer   | not null              |
| ```body```        | string    | not null              |
| ```location```    | string    | not null              |
| ```beer_id```     | string    | not null, foreign key |
| ```author_id```   | integer   | not null, indexed     |

* ```author_id``` references users
* index on ```:author_id```, ```unique: true``
* active storage association for images of beers/ breweries

## ```brewery_bars```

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

## ```beers```

| **column name**       | **data type** | **details**                   |
|-------------------|-----------|---------------------------|
| ```id```                | integer   | not null, primary key     |
| ```name```              | string    | not null, indexed, unique |
| ```brewery_id```        | integer   | not null, foreign key     |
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

## ```friends```

| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null, indexed, foreign key |
| ```user_id```     | integer   | not null, indexed, foreign key |

* ```user_id``` references Users id

## ```brewery_bar_likes```

| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null, foreign key          |
| ```business_id``` | integer   | not null, foreign key          |

* ```user_id``` references Users id
* ```business_id``` references breweries id

## ```beer_likes```

| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```user_id```     | integer   | not null, foreign key          |
| ```beer_id```     | integer   | not null, foreign key          |

* ```user_id``` references the Users id
* ```beer_id``` references the Beer id

## ```hours```

| **column name** | **data type** | **details**                        |
|-------------|-----------|--------------------------------|
| ```id```          | integer   | not null, indexed, primary key |
| ```location_id``` | integer   | not null, indexed, primary key |
| ```day```         | integer   | not null                       |
| ```start```       | integer   | not null                       |
| ```end```         | integer   | not null                       |

* ```location_id``` references the brewery/bar id