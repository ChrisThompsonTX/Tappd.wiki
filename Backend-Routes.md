[Home](https://github.com/ChrisThompsonTX/Tappd/wiki) | [Schema](https://github.com/ChrisThompsonTX/Tappd/wiki/Schema) | [Sample State](https://github.com/ChrisThompsonTX/Tappd/wiki/Sample-State) | [MVP list](https://github.com/ChrisThompsonTX/Tappd/wiki/MVP-List) | [Frontend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Frontend-Routes) | [Backend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Backend-Routes)

***

## HTML

* `GET` / `StaticPagesController#root`

## API Endpoints
### `users`
 * `GET` `/api/users/:id` - returns a users's profile page, including a feed of checkins
 * `POST` `/api/users` - users sign-up page
### `session`
 * `POST` `/api/session` - log-in user
 * `DELETE` `/api/session` - log-out user
### `beers`
 * `GET` `/api/beers` - returns all beers
 * `GET` `/api/beers/:id` - returns a single specific beer
 * `POST` `/api/beers` - creates a new beer
 * `PATCH` `/api/beers/:id` - edits an specific beer
 * `DELETE` `/api/beers/:id` - deletes a specific beer
### `checkins` 
 * `GET` `/api/checkins` - returns all checkins
 * `GET` `/api/checkins/:id` - returns a single specific checkin
 * `POST` `/api/checkins` - creates a new checkin
 * `PATCH` `/api/checkins/:id` - edits a specific checkin
 * `DELETE` `/api/checkins/:id` - deletes a specific checkin
### `breweryBar`
 * `GET` `/api/breweryBar` - returns all breweries and bars
 * `GET` `/api/breweryBar/:id` - returns a single specific brewery or bar
 * `POST` `/api/breweryBar` - creates a new brewery or bar
 * `PATCH` `/api/breweryBar/:id` - edits an existing specific brewery or bar
 * `DELETE` `/api/breweryBar/:id` - deletes a specific brewery or bar