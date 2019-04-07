# Client API Documentation

Your API Endpoint is : `https://api.backpulse.io/:sitename`.  
Where `:sitename` is your site's name.

Exemple of a successful request:
```json
{
    "status": "success",
    "code": 200,
    "message": "success",
    "payload": {}
}
```

Exemple of a 404 (not found) error:
```json
{
    "status": "error",
    "code": 404,
    "message": "not_found",
    "payload": null
}
```

## Routes
List of all available routes for the client api.

### About
Fetch about informations  
> GET `/about`  

Response:
```json
{
    "status": "success",
    "code": 200,
    "message": "success",
    "payload": {About}
}
```

### Contact
Fetch contact informations
> GET `/contact`

Response:
```json
{
    "status": "success",
    "code": 200,
    "message": "success",
    "payload": {Contact}
}
```

### Articles
* Fetch all articles of site. 
    > GET `/articles`  

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": []Article
    }
    ```

* Fetch specific article.
    > GET `/articles/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Article
    }
    ```

### Galleries
* Fetch all galleries of site.
    > GET `/galleries`  
    
    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": []Gallery
    }
    ```

* Fetch specific gallery.
    > GET `/gallery/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Gallery
    }
    ```

* Fetch default gallery.
    > GET `/galleries/default`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": DefaultGallery
    }
    ```

### Projects
* Fetch all projects of site.
    > GET `/projects`  
    
    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": []Project
    }
    ```

* Fetch specific project.
    > GET `/projects/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Project
    }
    ```

### Albums
* Fetch all albums of site.
    > GET `/albums`  
    
    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": []Album
    }
    ```

* Fetch specific album.
    > GET `/albums/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Album
    }
    ```

* Fetch specific track.
    > GET `/tracks/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Track
    }
    ```

### Video groups
* Fetch all video groups of site.
    > GET `/videogroups`  
    
    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": []VideoGroup
    }
    ```

* Fetch specific video group.
    > GET `/videogroups/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": VideoGroup
    }
    ```

* Fetch specific video.
    > GET `/videos/:shortid`

    Response:
    ```json
    {
        "status": "success",
        "code": 200,
        "message": "success",
        "payload": Video
    }
    ```