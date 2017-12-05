# Authentication

Street Manager will require authenticating and restricting access to users for the main functions of the application, including authorisation for certain functions (RBAC). This spike will cover what form of authentication and authorisation is required for the various users involved.

## Types of users and roles

* DfT (civil servants)
    * admin
    * planner
    * statistician
* Local authority (civil servants)
    * admin
    * planner
    * undertaker
    * inspector
* Special users (e.g. TfL civil servants)
    * admin
    * planner
    * undertaker
    * inspector
* Utilities/Promoters (e.g. Thames Water, National Grid, BT)
    * admin (only own details, users etc.)
    * planner
    * undertaker
* Contractors (working for Utilities/Promoters, need to submit start/stop dates)
    * undertaker
* Public
    * App developers (may need special case by case access to APIs to retrieve real time data)
    * Public data (not in scope for alpha)

## Authentication options

* Verify
* Gov Gateway (?)
* Custom authentication