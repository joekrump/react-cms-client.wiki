# API Server Notes

## Data structures for Server responses for CRUD methods 

In order for this application to properly function there are a few expectation it has about the format/structure of the data that it receives in responses form the server They are as follows:

### Create Request

**On Success**

**(WIP)** _Documentation coming soon_

**On Failure**

**(WIP)** _Documentation coming soon_

### Update Request

**On Success**

**(WIP)** _Documentation coming soon_

**On Failure**

**(WIP)** _Documentation coming soon_

### Delete Request

**On Success**

**(WIP)** _Documentation coming soon_

**On Failure**

**(WIP)** _Documentation coming soon_

### Index Request

**On Success**

**(WIP)** _Documentation coming soon_

**On Failure**

**(WIP)** _Documentation coming soon_

### Show Request
A HTTP request to get data for a specific resource entry ex. A book

**Expected Path**
`[HOST_PATH]/[resource name plural]/[resource id]`
ex. `http://localhost:3000/users/1`

**On Success**

```javascript
{
  data: {
    id: ...,
    ... // other attributes of the resource
  },
  ... // additional data if desired.
}
```
**On Failure**

```javascript
{
   header: ...,
   body: {
     message: 'A USEFUL ERROR MESSAGE',
     statusCode: 'The HTTP status code ex. 401',
    ...
   }
}
```

## Expected Stripe Responses

**(WIP)** _Documentation coming soon_

## Validation Error messages from Server

**(WIP)** _Documentation coming soon_