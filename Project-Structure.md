## Description
---
The goal of this project is to create a full stack application that can store and retrieve photos. There is a lot we
can do with this concept. We should aim to work on this project in iterations, with the first one being sufficient enough
to present to class. 

### Iteration 1

* Set up Server
    * Client Server
    * NodeJS Server
    * MongoDB Server
    * S3 Buckets
* Develop Client Side
    * Create Login Page
    * Create Main Page with Image Views
    * Create Upload Component
* Develop Server Side
    * Develop Login Routes
    * Develop Image Storage Routes
    * Develop Image Query Routes
    * Store Images in S3

### Iteration 2

* Docker Containers
    * Create Docker Images for each Service
    * Create docker-compose for Application
* Client Side
    * Add Google Maps Integration
    * Show dot-map of where a users pictures are from
    * Add functionality to view pictures by location
    * Add functionality to view map location by picture
    * Add time line functionality
* Server Side
    * Add Routes to grab photos by location
    * Create Kafka Server
    * Connect to Kafka from NodeJS
    * Develop Python Server
        * Connect to Kafka
        * Create Redis Instance
        * Install OpenCV
        * Store `face-count` in Redis


### Iteration 3

* Client Side
    * Build view to find photos by face
    * Show list of thumbnails
    * Add filter on face functionality
* Server Side
    * Use OpenCV to find and store faces for users
    * Create Face Tag in Mongo
    * Implement Functionality to find faces in pictures with OpenCV, then auto tag them
    * Implement functionality to find pictures by face tag

### Architecture of Last Iteration
