Welcome to the TutorIn wiki!

**Web URL** : 

**Requirements Doc** : 

## API REFERENCE

### 1. GET tutor/tutee ID  
        
  * Returns the tutor/tutee profile (default limit 15)

      **URL**             : [BASE_URL]/get/tutor/id OR [BASE_URL]/get/tutee/id

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`


### 1. GET all subject categories  
        
  * Returns all the subject categories

      **URL**             : [BASE_URL]/get/categories

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/dg4qr

      `http://binwatch-ghci.rhcloud.com/get/bins`

### 2. GET all subject preferences corresponding to a particular tutor/tutee  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/id/preferences

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`
 
### 2. GET filtered tutors  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/bins

      **METHOD**          : GET

      **QUERY PARAMS**    : [ area: <>, category: <>, mode: <online,offline> ]

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`

### 2. GET all available timeslots for a tutor
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/id/time

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`

### 2. GET all preferences  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/bins

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`

