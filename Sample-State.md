[Home](https://github.com/ChrisThompsonTX/Tappd/wiki) | [Schema](https://github.com/ChrisThompsonTX/Tappd/wiki/Schema) | [Sample State](https://github.com/ChrisThompsonTX/Tappd/wiki/Sample-State) | [MVP list](https://github.com/ChrisThompsonTX/Tappd/wiki/MVP-List) | [Frontend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Frontend-Routes) | [Backend Routes](https://github.com/ChrisThompsonTX/Tappd/wiki/Backend-Routes)

***

```
{
  entities: {
    checkins: {
      1: {
        id: 1,
        rating: 4.75,
        body: "Crisp and refreshing. Should have saved for a warm summer day.",
        location: "Norfolk Sr Citizens Center",
        beer_id: 2,
        author_id: 1
      },
      2: {
        id: 2,
        rating: 3.5,
        body: "Big, sharp, and very true to style. Balsamic and cranberry fade into oloroso sherry, with a substantial bready malt finish.",
        location: "Moody Tongue Brewing Company",
        beer_id: 1,
        author_id: 2
      },
      3: {
        id: 3,
        rating: 4.25,
        body: "Revision collaboration. Great beer from 2 great breweries. Juicy without the haze.",
        location: "Reseda",
        beer_id: 3,
        author_id: 3
      },
    },
    users: {
      1: {
        id: 1,
        username: "Dan P.",
        email: "dantheman@myspace.com"   
      },
      2: {
        id: 2,
        username: "Frank",
        email: "frankthetank@geocities.com"   
      },
    },
    breweriesBars: {
      1: {
        id: 1,
        name: "deGarde Brewing",
        address: "114 Ivy Ave",
        city: "Tillamook",
        state: "OR",
        country: "United States",
        zipCode: 97141,
        hoursId: 1,
        phoneNumber: "(503) 815-1635",
        distribution: "Micro Brewery",
        rating: 4.27,
        ratingTotal: 432,133,
        beerTotal: 208,
        managed: true,
        description: "Spontaneous beer. Drawing great inspiration from European traditions, but tailored for our specific place and time.",
        instagram: "http://instagram.com/degardebrewing",
        twitter: "https://twitter.com/DeGardeBrewing",
        facebook: "https://www.facebook.com/pages/De-Garde-Brewing/454141454626661?ref=hl",
        website: "http://www.degardebrewing.com/"
      },
      2: {
        id: 2,
        name: "Suarez Family Brewery",
        address: "2278 U.S. 9",
        city: "Hudson",
        state: "NY",
        country: "United States",
        zipCode: 12534,
        hoursId: 2,
        phoneNumber: "(518) 537-6464",
        distribution: "Micro Brewery",
        rating: 4.19,
        ratingTotal: 109,991,
        beerTotal: 87,
        managed: true,
        description: "We're a mom and pop production brewery specializing in ales of mixed fermentation, unfiltered lagers, and other crispy little beers. Brewer owned and operated.",
        instagram: "https://www.instagram.com/suarezfamilybrewery/",
        twitter: null,
        facebook: "https://www.facebook.com/suarezfamilybrewery",
        website: "http://suarezfamilybrewery.com/"
      },
    beers: {
      1: {
        id: 1,
        name: "State Pils",
        brewery_id: 2,
        style: "Pilsner - Other",
        checkins: 552,
        rating: 4.23,
        ratingTotal: 418,
        description: "New York State Ingredient Zwickl Pils",
        abv: 4.4, 
        ibu: 0,
      },
      2: {
        id: 2,
        name: "The Peach",
        brewery_id: 1,
        style: "American Wild Ale",
        checkins: 3927,
        rating: 4.53,
        ratingTotal: 3023,
        description: "A golden wild ale aged in Cognac barrels. After extended aging, this was transfered into oak tank and refermented with Oregon Peaches.",
        abv: 7.3, 
        ibu: 0,
      },
    friends: {
      1: {
        id: 1,
        user_id: 1,
        user_id: 2
      }
    breweryBarLikes: {
      1: {
        id: 1,
        user_id: 1,
        business_id: 2
      },
      2: {
        id: 2,
        user_id: 2,
        business_id: 1
      }
    beerLikes: {
      1: {
        id: 1,
        user_id: 1,
        beer_id: 2
      },
      2: {
        id: 2,
        user_id: 2,
        beer_id: 1
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    checkinForm: ["checkin body cannot be blank"],
  },
  session: { currentUserId: 2 }
}



```