Welcome to the TutorIn wiki!

**Web URL** : 

**Requirements Doc** : 

## API REFERENCE

### 1. GET all tutors/tutees  
        
  * Returns all tutor/tutee profiles

      **URL**             : [BASE_URL]/get/tutors/id OR [BASE_URL]/get/tutees

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/9ztfn

      `http://tutorin-ghci.rhcloud.com/get/tutor/1`

### 2. GET tutor/tutee ID  
        
  * Returns the tutor/tutee profile

      **URL**             : [BASE_URL]/get/tutor/id OR [BASE_URL]/get/tutee/id

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/9ztfn

      `http://tutorin-ghci.rhcloud.com/get/tutor/1`


### 3. GET all subject categories  
        
  * Returns all the subject categories

      **URL**             : [BASE_URL]/get/categories

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/1ab9c3

      `http://tutorin-ghci.rhcloud.com/get/categories`

### 4. GET all subject preferences corresponding to a particular tutor/tutee  
        
  * Returns all the subject preferences (default limit 15)

      **URL**             : [BASE_URL]/get/tutor/id/pref

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/1ab9c3

      `http://tutorin-ghci.rhcloud.com/get/tutor/1/pref`
 
### 5. GET filtered tutors  
        
  * Returns all the tutors after applying the required filters (default limit 15)

      **URL**             : [BASE_URL]/get/tutors/filter=

      **METHOD**          : GET

      **QUERY PARAMS**    : [ area: <>, category: <>, mode: <online,offline> ]

      **Response Format** : https://api.myjson.com/bins/9ztfn

      `http://tutorin-ghci.rhcloud.com/get/tutors/filter=law`

### 6. GET all available timeslots for a tutor
        
  * Returns all the available tutor timeslots (default limit 15)

      **URL**             : [BASE_URL]/get/tutors/filter=

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/f8fk3

      `http://tutorin-ghci.rhcloud.com/get/tutors/`

### 7. GET all sessions for a tutor/tutee
        
  * Returns all the session for that entity (default limit 15)

      **URL**             : [BASE_URL]/get/tutor/id/sessions

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/f8fk3

      `http://tutorin-ghci.rhcloud.com/get/tutor/id/sessions`

### 8. GET a session id for a tutor/tutee
        
  * Returns the session with this id (default limit 15)

      **URL**             : [BASE_URL]/get/session/id

      **METHOD**          : GET

      **Response Format** : https://api.myjson.com/bins/f8fk3

      `http://tutorin-ghci.rhcloud.com/get/session/id`

### 9. UPDATE a session for a tutor/tutee
        
  * Updates the session with this id (default limit 15)

      **URL**             : [BASE_URL]/post/session/id

      **METHOD**          : POST

      **Response Format** : https://api.myjson.com/bins/f8fk3

      `http://tutorin-ghci.rhcloud.com/post/session/id`
