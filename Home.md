Welcome to the TutorIn wiki!

**Web URL** : 

**Requirements Doc** : 

## API REFERENCE

### 1. GET tutor/tutee ID  
        
  * Returns the tutor/tutee profile (default limit 15)

      **URL**             : [BASE_URL]/get/tutor/id OR [BASE_URL]/get/tutee/id

      **METHOD**          : GET

      **Response Format** : http://myjson.com/sv9b7

      `http://binwatch-ghci.rhcloud.com/get/tutor/1`


### 2. GET all subject categories  
        
  * Returns all the subject categories

      **URL**             : [BASE_URL]/get/categories

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/dg4qr

      `http://binwatch-ghci.rhcloud.com/get/categories`

### 3. GET all subject preferences corresponding to a particular tutor/tutee  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/tutor/id/preferences

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/tutor/1/preferences`
 
### 4. GET filtered tutors  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/tutee/id/tutors

      **METHOD**          : GET

      **QUERY PARAMS**    : [ area: <>, category: <>, mode: <online,offline> ]

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/tutee/1/tutors`

### 5. GET all available timeslots for a tutor
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/tutee/id/tutor/id/time

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/tutee/3/tutor/4/time`

### 6. GET all preferences  
        
  * Returns all the subject categories (default limit 15)

      **URL**             : [BASE_URL]/get/bins

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/3omdc

      `http://binwatch-ghci.rhcloud.com/get/bins`

