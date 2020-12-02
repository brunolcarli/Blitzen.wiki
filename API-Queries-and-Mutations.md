# Index

- [Queries](https://github.com/brunolcarli/Blitzen/wiki/API-Queries-and-Mutations#queries)
    + [ongs](https://github.com/brunolcarli/Blitzen/wiki/API-Queries-and-Mutations#ongs)
- [Mutations](https://github.com/brunolcarli/Blitzen/wiki/API-Queries-and-Mutations#mutations)
    + [create_ong](https://github.com/brunolcarli/Blitzen/wiki/API-Queries-and-Mutations#create_ong)

# Queries

Query is a read operation.
Use queries to get and filter data from database to fulfill forms and render information on a front end application.
## ongs

Query all registered ONGs.

Example:

```js
query{
  ongs{
    edges{
      node{
        id
        name
        phone_contact
    	address
        country
        state
        city
        geolocation{
          latitude
          longitude
        }
        short_description
        description
        donation_link
      }
    }
  }
}
```

API response example:

```json
{
  "data": {
    "ongs": {
      "edges": [
        {
          "node": {
            "id": "T05HVHlwZTox",
            "name": "WTV: Whatever",
            "phone_contact": "0800-7070",
            "address": "Evergreen Terrace, 742",
            "country": "US",
            "state": "US-OR",
            "city": "Springfield",
            "geolocation": {
              "latitude": 44.0613302,
              "longitude": -123.0353528
            },
            "short_description": "we help people contributing with food and clothing"
            "description": "lorem ipsum dolor sit ..."
            "donation_link": "http:donation.paypal/some_donation_link"
          }
        }
      ]
    }
  }
}
```

The above example illustrates all fields from the query, although being an GraphQL request, you can build the payload containing only the fields of your interest.

## filters

- `name`: Filter by exact name.
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(name: "BAFB: Baz Association of Foo Bar"){
      edges{
        node{
          name
        }
      }
    }
  }
```

- `name__icontains`: Filter by partial name.
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(name__icontains: "BAFB"){
      edges{
        node{
          name
        }
      }
    }
  }
```

- `name__in`: Filter by a list of names.
    + **Data Type**:  `list` of `string`;
    * example:

```js
  query{
    ongs(name__in: ["BAFB: Baz Association of Foo Bar", "Greenpeace"]){
      edges{
        node{
          name
        }
      }
    }
  }
```

- `phone_contact`: Filter by exact phone number.
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(phone_contact: "+552498877-7070"){
      edges{
        node{
          name
          phone_contact
        }
      }
    }
  }
```

- `phone_contact__in`: Filter by list of phone numbers.
    + **Data Type**:  `list` of `string`;
    * example:

```js
  query{
    ongs(phone_contact__in: ["+552498877-7070", "+552498877-9070", "+552498877-7077"]){
      edges{
        node{
          name
          phone_contact
        }
      }
    }
  }
```

- `address`: Filter by exact address.
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(address: "Evergreen Terrace, 742"){
      edges{
        node{
          name
          address
        }
      }
    }
  }
```

- `address__in`: Filter by list of addresses.
    + **Data Type**:  `list` of `string`;
    * example:

```js
  query{
    ongs(address__in: ["Evergreen Terrace, 742", "Rua XV de Novembro"]){
      edges{
        node{
          name
          address
        }
      }
    }
  }
```
- `address__icontains`: Filter by partial address.
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(address: "Evergreen"){
      edges{
        node{
          name
          address
        }
      }
    }
  }
```

- `country`: Filter by country
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(country: "BR"){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

- `country__in`: Filter by list of countries
    + **Data Type**: `list` of `string`;
    * example:

```js
  query{
    ongs(country__in: ["BR", "US"]){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

- `state`: Filter by State
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(state: "PR"){
      edges{
        node{
          name
          state
        }
      }
    }
  }
```
- `state__in`: Filter by list of States.
    + **Data Type**:  `list` of `string`;
    * example:

```js
  query{
    ongs(state__in: ["PR", "SP"]){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

- `city`:
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(city: "Curitiba"){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

- `city__in`: Filter by list of cities
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(city__in: ["Curitiba", "New York"]){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

- `city__icontains`: Filter by partial city name
    + **Data Type**: `string`;
    * example:

```js
  query{
    ongs(city__icontains: "São P"){
      edges{
        node{
          name
          country
        }
      }
    }
  }
```

<hr />

# Mutations

Mutations are write operations.

## create_ong

Register a new ONG on database.

Example:

```js

mutation{
  create_ong(input:{
    name: "WTV: Whatever 2"
    phone_contact: "0800-7070"
    address: "Evergreen Terrace, 742"
    country: "US"
    state: "US-OR"
    city: "Springfield"
    geolocation: {
      latitude: 44.0613302
      longitude: -123.0353528
    }
    short_description: "we help people contributing with food and clothing"
    description: "lorem ipsum dolor sit ..."
  }){
    ong{
      id
      name
      phone_contact
      address
      country
      state
      city
      geolocation{
        latitude
        longitude
      }
      short_description
      description
    }
  }
}
```

API response example:

```json
{
  "data": {
    "create_ong": {
      "ong": {
        "id": "T05HVHlwZToy",
        "name": "WTV: Whatever 2",
        "phone_contact": "0800-7070",
        "address": "Evergreen Terrace, 742",
        "country": "US",
        "state": "US-OR",
        "city": "Springfield",
        "geolocation": {
          "latitude": 44.0613302,
          "longitude": -123.0353528
        },
        "short_description": "we help people contributing with food and clothing",
        "description": "lorem ipsum dolor sit ..."
      }
    }
  }
}
```