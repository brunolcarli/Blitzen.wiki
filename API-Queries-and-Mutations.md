# Queries

Query is a read operation.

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
        cnas{
          registration_number
        }
        federal_public_utility_certificate{
          cnpj
          mj_process
        }
        state_public_utility_certificate{
          cnpj
          mj_process
        }
        municipal_public_utility_certificate{
          cnpj
          mj_process
        }
        phone_contact
    		address
        country
        state
        city
        geolocation{
          latitude
          longitude
        }
        description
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
            "cnas": {
              "registration_number": "0000000"
            },
            "federal_public_utility_certificate": {
              "cnpj": "98217387912",
              "mj_process": "23913-012-031"
            },
            "state_public_utility_certificate": {
              "cnpj": "97387912",
              "mj_process": "23913-0121"
            },
            "municipal_public_utility_certificate": {
              "cnpj": "214897867823",
              "mj_process": "38478238432"
            },
            "phone_contact": "0800-7070",
            "address": "Evergreen Terrace, 742",
            "country": "US",
            "state": "US-OR",
            "city": "Springfield",
            "geolocation": {
              "latitude": 44.0613302,
              "longitude": -123.0353528
            },
            "description": "We help people"
          }
        }
      ]
    }
  }
}
```


# Mutations

Mutations are write operations.

## create_ong

Register a new ONG on database.

Example:

```js

mutation{
  create_ong(input:{
    name: "WTV: Whatever 2"
    cnas_registration_number: "0000000"
    phone_contact: "0800-7070"
    address: "Evergreen Terrace, 742"
    country: "US"
    state: "US-OR"
    city: "Springfield"
    geolocation: {
      latitude: 44.0613302
      longitude: -123.0353528
    }
    federal_public_utility_certificate:{
      cnpj: "98217387912"
      mj_process: "23913-012-031"
    }
    state_public_utility_certificate:{
      cnpj: "97387912"
      mj_process: "23913-0121"
    }
    municipal_public_utility_certificate:{
      cnpj:"214897867823"
      mj_process: "38478238432"
    }
    description: "We help people"
  }){
    ong{
      id
      name
      cnas{
        registration_number
      }
      federal_public_utility_certificate{
        cnpj
        mj_process
      }
      state_public_utility_certificate{
        cnpj
        mj_process
      }
      municipal_public_utility_certificate{
        cnpj
        mj_process
      }
      phone_contact
      address
      country
      state
      city
      geolocation{
        latitude
        longitude
      }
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
        "cnas": {
          "registration_number": "0000000"
        },
        "federal_public_utility_certificate": {
          "cnpj": "98217387912",
          "mj_process": "23913-012-031"
        },
        "state_public_utility_certificate": {
          "cnpj": "97387912",
          "mj_process": "23913-0121"
        },
        "municipal_public_utility_certificate": {
          "cnpj": "214897867823",
          "mj_process": "38478238432"
        },
        "phone_contact": "0800-7070",
        "address": "Evergreen Terrace, 742",
        "country": "US",
        "state": "US-OR",
        "city": "Springfield",
        "geolocation": {
          "latitude": 44.0613302,
          "longitude": -123.0353528
        },
        "description": "We help people"
      }
    }
  }
}
```