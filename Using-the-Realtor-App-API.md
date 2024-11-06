Once the app and database are up and running, one can use the API in the following way.

If the database has tables but no records, first create a user.


To set up the database with data, do the following steps:
1. Create a user by using the sign up API call.
2. Create a realty listing by using the POST Add Home API call.

# Create a User

Create a user by using the Sign Up API Call:

_Example_

POST Signup

`http://localhost:3000/auth/signup/REALTOR`

Body raw (json)

```
{
    "name": "Mike",
    "phone": "(555) 555 5555",
    "email": "jake3744@statefarm.com",
    "password": "pineapple",
    "productKey": "$2a$10$CHWkvyA5h2XJnzeQKQOKb.gD/xwOMDdbLkfEhen0ozQFS4eN9NYru"
}
```

The API documentation with examples is at the Postman documentation page.

[Postman Documentation](https://documenter.getpostman.com/view/25366545/2s9YXiYMRG)

# Create a Realty Listing