## API

Here is the documentation of all the APIs available in sc-task.

## Authentication

### 1. Login User/ Get User Token
**Description:**  Login user to system/ Get access token for a user.

**Method:**  POST

**URL:**  
   ```
      /users/login
   ```

**Request Body:**  
   ```
      {
           "username": <username>,
           "password": <password>
      }
   ```
**Response Body:**  
   ```
      {
           "access_token": <token>
      }
   ``` 

## JsonPatch: Below API requires authorization header with access token fetched from above API.

### 1. Apply JsonPatch
**Description:**  Apply JsonPatch document to provided JSON Object.

**Method:**  POST

**URL:**  
   ```
      /jsonpatch
   ```

**Request Body:**  
   ```
      {
          "document": {},                       //json object over which json patch will be applied          
          "patch":[{}]                          //json patch   
      }
   ```
**Response Body:**  200 status code with applied json patch over the object.

## Thumbnail: Below API requires authorization header with access token fetched from above API.

### 1. Create Thumbnail
**Description:**  Create thumbnail of 50*50 for provided image.

**Method:**  POST

**URL:**  
   ```
      /thumbnail
   ```

**Request Body:**  
   ```
      {
          "path": <image_path>
      }
   ```
**Response Body:** 
   ```
      {
          "width": 50,
          "height": 50,
          "data": {
             "type": "",
             "data": buffer  
          }
      }
   ```
