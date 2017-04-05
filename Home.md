Welcome to the documentation wiki!
---
### You can find more information here:
* Project Structure
* Client Requirements
* Image Server
* Image DB Schema
* Face Finder

### Best Practices
* Keep Master Clean ( i.e. Do not push breaking changes to master)
* Merge branched into Test. Then merge test into master when a feature is done.
* Issue specific branch names.
    * Branch names should follow pattern: `issue<issue #>-<issue description>` (ex: `issue32-sendPicturesToS3`)
    * For hot fixes branch name should follow pattern: `issueX-<hotfix description>` (ex: `issueX-removeReturn`)
    * Hot fixes are quick changes where the overhead of creating an issue is too much
* Special Branches:
    * Master - Master is reserved for the latest full features only
        * Do *NOT* push breaking changes to `master`
    * Test - area for dev work. Used for working on different features
    * FeatureV# - Used to store previous working features. Where # is the feature number
        * After merging to `master`, `git checkout -b featureV#` to save working versions

### Quick Libraries
* Client 
    * EmberJS
    * AngularJS
    * Bootstrap4
    * Google Maps Plugin
* Image Server
    * NodeJS
    * ExpressJS
    * Mongoose
    * Amazon S3 sdk
    * Kafka Driver
    * EXIF Image Data
* Image DB
    * MongoDB
    * NoSQL
* Message Queue
    * Kafka
* Face Finder
    * Flask
    * OpenCV
        * Template Matching
        * Face Finding
    * Python-redis
* Face Store
    * Redis




