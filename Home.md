# OCARIoT API Gateway

This is the single-entry point for interaction between the OCARIoT clients (Data Acquisition App, OCARIoT App, OCARIoT dashboard and Embedded Gateway) and microservices. Acting as a reverse proxy, the API Gateway integrates all the microservice APIs in a single RESTful API, abstracting the complexities of the OCARIoT microservice platform and simplifying the communication for OCARIoT clients. It also implements a set of transversal features, e.g., authentication and authorization policies, load balancing, rate limiter, etc.

### Getting started

This documentation describes all possible responses for all routes mapped in this component, with different response types and errors separated by feature. In addition to describing who is allowed to access each route.

Visit [auth](https://github.com/ocariot/api-gateway/wiki/POST-Auth) to understand a little about the authentication mechanism and how to use it. After that, just explore the other available routes.

### Route permissions

The scopes of each user are detailed [here](https://github.com/ocariot/api-gateway/wiki/Users-available-on-the-platform), where for example a Family user can read data from a child (children:read, which is the scope of the [GET child by ID](https://github.com/ocariot/api-gateway/wiki/GET-child-by-ID) route), but the child must be associated with it to make this possible.

Most of the mapped routes have some similar permission details that were implemented through authorization policies here in the API Gateway, these details are explained (and highlighted in bold) in 'description' section of each route.

### Query string support

Some GET ALL routes support the use of query strings, and on each of these routes there are specific usage examples.

For more details go to the [Query Strings](https://github.com/ocariot/api-gateway/wiki/Query-strings) section.

## Microservice endpoints

## Account

### users     
              
* **DELETE users** - [https://localhost/v1/users/{user_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-users) 
* **PUT users.password** - [https://localhost/v1/users/{user_id}/password](https://github.com/ocariot/api-gateway/wiki/PUT-users.password) 
* **POST users.reset-password** - [https://localhost/v1/users/{user_id}/reset-password](https://github.com/ocariot/api-gateway/wiki/POST-users.reset_password) 
* **POST users.types.scopes** - [https://localhost/v1/users/types/{user_type}/scopes](https://github.com/ocariot/api-gateway/wiki/POST-users.types.scopes)

### institutions

* **POST institutions** - [](https://github.com/ocariot/api-gateway/wiki/POST-institutions)
* **GET institutions** - [](https://github.com/ocariot/api-gateway/wiki/GET-institutions)
* **GET institutions.inst_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-institution-by-ID)
* **PATCH institutions.inst_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-institution-by-ID)
* **DELETE institutions.inst_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-by-ID)

### children

* **POST children** - [](https://github.com/ocariot/api-gateway/wiki/POST-children)
* **GET children** - [](https://github.com/ocariot/api-gateway/wiki/GET-children)
* **GET children.child_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-by-ID)
* **PATCH children.child_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-child-by-ID)

### educators

* **POST educators** - [](https://github.com/ocariot/api-gateway/wiki/POST-educators)
* **GET educators** - [](https://github.com/ocariot/api-gateway/wiki/GET-educators)
* **GET educators.edu_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-educator-by-ID)
* **PATCH educators.edu_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-educator-by-ID)

### educators.children.groups

* **POST educators.children.groups** - [](https://github.com/ocariot/api-gateway/wiki/POST-educator-children-group)
* **GET educators.children.groups** - [](https://github.com/ocariot/api-gateway/wiki/GET-educator-children-groups)
* **GET educators.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-educator-children-group-by-ID)
* **PATCH educators.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-educator-children-group-by-ID)
* **DELETE educators.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-educator-children-group-by-ID)

### families

* **POST families** - [](https://github.com/ocariot/api-gateway/wiki/POST-families)
* **GET families** - [](https://github.com/ocariot/api-gateway/wiki/GET-families)
* **GET families.family_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-family-by-ID)
* **PATCH families.family_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-family-by-ID)

### families.children

* **GET families.children** - [](https://github.com/ocariot/api-gateway/wiki/GET-families.children)
* **POST families.children** - [](https://github.com/ocariot/api-gateway/wiki/POST-families.children)
* **DELETE families.children** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-families.children)

### healthprofessionals

* **POST healthprofessionals** - [](https://github.com/ocariot/api-gateway/wiki/POST-healthprofessionals)
* **GET healthprofessionals** - [](https://github.com/ocariot/api-gateway/wiki/GET-healthprofessionals)
* **GET healthprofessionals.hprof_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-by-ID)
* **PATCH healthprofessionals.hprof_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-health-professional-by-ID)

### healthprofessionals.children.groups

* **POST healthprofessionals.children.groups** - [](https://github.com/ocariot/api-gateway/wiki/POST-health-professional-children-group)
* **GET healthprofessionals.children.groups** - [](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-children-groups)
* **GET healthprofessionals.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-children-group-by-ID)
* **PATCH healthprofessionals.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-health-professional-children-group-by-ID)
* **DELETE healthprofessionals.children.groups.group_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-health-professional-children-group-by-ID)

### applications

* **POST applications** - [](https://github.com/ocariot/api-gateway/wiki/POST-applications)
* **GET applications** - [](https://github.com/ocariot/api-gateway/wiki/GET-applications)
* **GET applications.app_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-application-by-ID)
* **PATCH applications.app_id** - [](https://github.com/ocariot/api-gateway/wiki/PATCH-application-by-ID)

## IoT Tracking

### children.physicalactivities

* **POST children.physicalactivities** - [](https://github.com/ocariot/api-gateway/wiki/POST-child-physical-activity)
* **GET children.physicalactivities** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-physical-activities)
* **GET children.physicalactivities.activity_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-physical-activity-by-ID)
* **DELETE children.physicalactivities.activity_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-child-physical-activity-by-ID)

### children.logs

* **POST children.logs** - [](https://github.com/ocariot/api-gateway/wiki/POST-child-logs)
* **GET children.logs** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-logs)
* **GET children.logs.resource** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-logs-by-resource)

### children.sleep

* **POST children.sleep** - [](https://github.com/ocariot/api-gateway/wiki/POST-child-sleep)
* **GET children.sleep** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-sleep)
* **GET children.sleep.sleep_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-sleep-by-ID)
* **DELETE children.sleep.sleep_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-sleep-by-ID)

### children.weights

* **POST children.weights** - [](https://github.com/ocariot/api-gateway/wiki/POST-child-weight)
* **GET children.weights** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-weight)
* **GET children.weights.weight_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-weight-by-ID)
* **DELETE children.weights.weight_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-child-weight-by-ID)

### children.bodyfats

* **POST children.bodyfats** - [](https://github.com/ocariot/api-gateway/wiki/POST-child-body-fat)
* **GET children.bodyfats** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-body-fats)
* **GET children.bodyfats.bodyfat_id** - [](https://github.com/ocariot/api-gateway/wiki/GET-child-body-fat-by-ID)
* **DELETE children.bodyfats.bodyfat_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-child-body-fat-by-ID)

### institutions.environments

* **POST institutions.environments** - [](https://github.com/ocariot/api-gateway/wiki/POST-institution-environment)
* **GET institutions.environments** - [](https://github.com/ocariot/api-gateway/wiki/GET-institution-environments)
* **DELETE institutions.environments** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-environments)
* **DELETE institutions.environments.environment_id** - [](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-environment-by-ID)

## Data Sync Agent

### fitbit

* **GET fitbit** - [](https://github.com/ocariot/api-gateway/wiki/GET-fitbit)

### fitbit.subscriber

* **GET fitbit.subscriber** - [](https://github.com/ocariot/api-gateway/wiki/GET-fitbit-subscriber)
* **POST fitbit.subscriber** - [](https://github.com/ocariot/api-gateway/wiki/POST-fitbit-subscriber)

### users.fitbit.auth

* **POST users.fitbit.auth** - [](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-auth)
* **GET users.fitbit.auth** - [](https://github.com/ocariot/api-gateway/wiki/GET-user-fitbit-auth)
* **POST users.fitbit.auth.revoke** - [](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-auth-revoke)

### users.fitbit.sync

* **POST users.fitbit.sync** - [](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-sync)