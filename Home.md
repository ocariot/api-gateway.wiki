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

### auth

* **POST auth** - [https://localhost/v1/auth](https://github.com/ocariot/api-gateway/wiki/POST-Auth)

### users     
              
* **DELETE users** - [https://localhost/v1/users/{user_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-users) 
* **PUT users.password** - [https://localhost/v1/users/{user_id}/password](https://github.com/ocariot/api-gateway/wiki/PUT-users.password) 
* **POST users.reset-password** - [https://localhost/v1/users/{user_id}/reset-password](https://github.com/ocariot/api-gateway/wiki/POST-users.reset_password) 
* **POST users.types.scopes** - [https://localhost/v1/users/types/{user_type}/scopes](https://github.com/ocariot/api-gateway/wiki/POST-users.types.scopes)

### institutions

* **POST institutions** - [https://localhost/v1/institutions](https://github.com/ocariot/api-gateway/wiki/POST-institutions)
* **GET institutions** - [https://localhost/v1/institutions](https://github.com/ocariot/api-gateway/wiki/GET-institutions)
* **GET institutions.inst_id** - [https://localhost/v1/institutions/{institution_id}](https://github.com/ocariot/api-gateway/wiki/GET-institution-by-ID)
* **PATCH institutions.inst_id** - [https://localhost/v1/institutions/{institution_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-institution-by-ID)
* **DELETE institutions.inst_id** - [https://localhost/v1/institutions/{institution_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-by-ID)

### children

* **POST children** - [https://localhost/v1/children](https://github.com/ocariot/api-gateway/wiki/POST-children)
* **GET children** - [https://localhost/v1/children](https://github.com/ocariot/api-gateway/wiki/GET-children)
* **GET children.child_id** - [https://localhost/v1/children/{child_id}](https://github.com/ocariot/api-gateway/wiki/GET-child-by-ID)
* **PATCH children.child_id** - [https://localhost/v1/children/{child_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-child-by-ID)

### educators

* **POST educators** - [https://localhost/v1/educators](https://github.com/ocariot/api-gateway/wiki/POST-educators)
* **GET educators** - [https://localhost/v1/educators](https://github.com/ocariot/api-gateway/wiki/GET-educators)
* **GET educators.edu_id** - [https://localhost/v1/educators/{educator_id}](https://github.com/ocariot/api-gateway/wiki/GET-educator-by-ID)
* **PATCH educators.edu_id** - [https://localhost/v1/educators/{educator_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-educator-by-ID)

### educators.children.groups

* **POST educators.children.groups** - [https://localhost/v1/educators/{educator_id}/children/groups](https://github.com/ocariot/api-gateway/wiki/POST-educator-children-group)
* **GET educators.children.groups** - [https://localhost/v1/educators/{educator_id}/children/groups](https://github.com/ocariot/api-gateway/wiki/GET-educator-children-groups)
* **GET educators.children.groups.group_id** - [https://localhost/v1/educators/{educator_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/GET-educator-children-group-by-ID)
* **PATCH educators.children.groups.group_id** - [https://localhost/v1/educators/{educator_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-educator-children-group-by-ID)
* **DELETE educators.children.groups.group_id** - [https://localhost/v1/educators/{educator_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-educator-children-group-by-ID)

### families

* **POST families** - [https://localhost/v1/families](https://github.com/ocariot/api-gateway/wiki/POST-families)
* **GET families** - [https://localhost/v1/families](https://github.com/ocariot/api-gateway/wiki/GET-families)
* **GET families.family_id** - [https://localhost/v1/families/{family_id}](https://github.com/ocariot/api-gateway/wiki/GET-family-by-ID)
* **PATCH families.family_id** - [https://localhost/v1/families/{family_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-family-by-ID)

### families.children

* **GET families.children** - [https://localhost/v1/families/{family_id}/children](https://github.com/ocariot/api-gateway/wiki/GET-families.children)
* **POST families.children** - [https://localhost/v1/families/{family_id}/children/{child_id}](https://github.com/ocariot/api-gateway/wiki/POST-families.children)
* **DELETE families.children** - [https://localhost/v1/families/{family_id}/children/{child_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-families.children)

### healthprofessionals

* **POST healthprofessionals** - [https://localhost/v1/healthprofessionals](https://github.com/ocariot/api-gateway/wiki/POST-healthprofessionals)
* **GET healthprofessionals** - [https://localhost/v1/healthprofessionals](https://github.com/ocariot/api-gateway/wiki/GET-healthprofessionals)
* **GET healthprofessionals.hprof_id** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-by-ID)
* **PATCH healthprofessionals.hprof_id** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-health-professional-by-ID)

### healthprofessionals.children.groups

* **POST healthprofessionals.children.groups** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}/children/groups](https://github.com/ocariot/api-gateway/wiki/POST-health-professional-children-group)
* **GET healthprofessionals.children.groups** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}/children/groups](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-children-groups)
* **GET healthprofessionals.children.groups.group_id** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/GET-health-professional-children-group-by-ID)
* **PATCH healthprofessionals.children.groups.group_id** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-health-professional-children-group-by-ID)
* **DELETE healthprofessionals.children.groups.group_id** - [https://localhost/v1/healthprofessionals/{healthprofessional_id}/children/groups/{group_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-health-professional-children-group-by-ID)

### applications

* **POST applications** - [https://localhost/v1/applications](https://github.com/ocariot/api-gateway/wiki/POST-applications)
* **GET applications** - [https://localhost/v1/applications](https://github.com/ocariot/api-gateway/wiki/GET-applications)
* **GET applications.app_id** - [https://localhost/v1/applications/{application_id}](https://github.com/ocariot/api-gateway/wiki/GET-application-by-ID)
* **PATCH applications.app_id** - [https://localhost/v1/applications/{application_id}](https://github.com/ocariot/api-gateway/wiki/PATCH-application-by-ID)

## IoT Tracking

### children.physicalactivities

* **POST children.physicalactivities** - [https://localhost/v1/children/{child_id}/physicalactivities](https://github.com/ocariot/api-gateway/wiki/POST-child-physical-activity)
* **GET children.physicalactivities** - [https://localhost/v1/children/{child_id}/physicalactivities](https://github.com/ocariot/api-gateway/wiki/GET-child-physical-activities)
* **GET children.physicalactivities.activity_id** - [https://localhost/v1/children/{child_id}/physicalactivities/{physicalactivity_id}](https://github.com/ocariot/api-gateway/wiki/GET-child-physical-activity-by-ID)
* **DELETE children.physicalactivities.activity_id** - [https://localhost/v1/children/{child_id}/physicalactivities/{physicalactivity_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-child-physical-activity-by-ID)

### children.logs

* **POST children.logs** - [https://localhost/v1/children/{child_id}/logs/{resource}](https://github.com/ocariot/api-gateway/wiki/POST-child-logs)
* **GET children.logs** - [https://localhost/v1/children/{child_id}/logs/date/{date_start}/{date_end}](https://github.com/ocariot/api-gateway/wiki/GET-child-logs)
* **GET children.logs.resource** - [https://localhost/v1/children/{child_id}/logs/{resource}/date/{date_start}/{date_end}](https://github.com/ocariot/api-gateway/wiki/GET-child-logs-by-resource)

### children.sleep

* **POST children.sleep** - [https://localhost/v1/children/{child_id}/sleep](https://github.com/ocariot/api-gateway/wiki/POST-child-sleep)
* **GET children.sleep** - [https://localhost/v1/children/{child_id}/sleep](https://github.com/ocariot/api-gateway/wiki/GET-child-sleep)
* **GET children.sleep.sleep_id** - [https://localhost/v1/children/{child_id}/sleep/{sleep_id}](https://github.com/ocariot/api-gateway/wiki/GET-child-sleep-by-ID)
* **DELETE children.sleep.sleep_id** - [https://localhost/v1/children/{child_id}/sleep/{sleep_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-sleep-by-ID)

### children.weights

* **POST children.weights** - [https://localhost/v1/children/{child_id}/weights](https://github.com/ocariot/api-gateway/wiki/POST-child-weight)
* **GET children.weights** - [https://localhost/v1/children/{child_id}/weights](https://github.com/ocariot/api-gateway/wiki/GET-child-weight)
* **GET children.weights.weight_id** - [https://localhost/v1/children/{child_id}/weights/{weight_id}](https://github.com/ocariot/api-gateway/wiki/GET-child-weight-by-ID)
* **DELETE children.weights.weight_id** - [https://localhost/v1/children/{child_id}/weights/{weight_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-child-weight-by-ID)

### children.bodyfats

* **POST children.bodyfats** - [https://localhost/v1/children/{child_id}/bodyfats](https://github.com/ocariot/api-gateway/wiki/POST-child-body-fat)
* **GET children.bodyfats** - [https://localhost/v1/children/{child_id}/bodyfats](https://github.com/ocariot/api-gateway/wiki/GET-child-body-fats)
* **GET children.bodyfats.bodyfat_id** - [https://localhost/v1/children/{child_id}/bodyfats/{bodyfat_id}](https://github.com/ocariot/api-gateway/wiki/GET-child-body-fat-by-ID)
* **DELETE children.bodyfats.bodyfat_id** - [https://localhost/v1/children/{child_id}/bodyfats/{bodyfat_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-child-body-fat-by-ID)

### institutions.environments

* **POST institutions.environments** - [https://localhost/v1/institutions/{institution_id}/environments](https://github.com/ocariot/api-gateway/wiki/POST-institution-environment)
* **GET institutions.environments** - [https://localhost/v1/institutions/{institution_id}/environments](https://github.com/ocariot/api-gateway/wiki/GET-institution-environments)
* **DELETE institutions.environments** - [https://localhost/v1/institutions/{institution_id}/environments](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-environments)
* **DELETE institutions.environments.environment_id** - [https://localhost/v1/institutions/{institution_id}/environments/{environment_id}](https://github.com/ocariot/api-gateway/wiki/DELETE-institution-environment-by-ID)

## Data Sync Agent

### fitbit

* **GET fitbit** - [https://localhost/v1/fitbit](https://github.com/ocariot/api-gateway/wiki/GET-fitbit)

### fitbit.subscriber

* **GET fitbit.subscriber** - [https://localhost/v1/fitbit/subscriber](https://github.com/ocariot/api-gateway/wiki/GET-fitbit-subscriber)
* **POST fitbit.subscriber** - [https://localhost/v1/fitbit/subscriber](https://github.com/ocariot/api-gateway/wiki/POST-fitbit-subscriber)

### users.fitbit.auth

* **POST users.fitbit.auth** - [https://localhost/v1/users/{user_id}/fitbit/auth](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-auth)
* **GET users.fitbit.auth** - [https://localhost/v1/users/{user_id}/fitbit/auth](https://github.com/ocariot/api-gateway/wiki/GET-user-fitbit-auth)
* **POST users.fitbit.auth.revoke** - [https://localhost/v1/users/{user_id}/fitbit/auth/revoke](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-auth-revoke)

### users.fitbit.sync

* **POST users.fitbit.sync** - [https://localhost/v1/users/{user_id}/fitbit/sync](https://github.com/ocariot/api-gateway/wiki/POST-user-fitbit-sync)

## Questionnaires

### Q1Sociodemographic

* **GET q1sociodemographics.count** - https://localhost/v1/q1sociodemographics/count
* **PUT q1sociodemographics.id** - https://localhost/v1/q1sociodemographics/{id}
* **PATCH q1sociodemographics.id** - https://localhost/v1/q1sociodemographics/{id}
* **GET q1sociodemographics.id** - https://localhost/v1/q1sociodemographics/{id}
* **DELETE q1sociodemographics.id** - https://localhost/v1/q1sociodemographics/{id}
* **POST q1sociodemographics** - https://localhost/v1/q1sociodemographics
* **PATCH q1sociodemographics** - https://localhost/v1/q1sociodemographics
* **GET q1sociodemographics** - https://localhost/v1/q1sociodemographics

### Q21ChildsHealthConditions

* **GET q21childshealthconditions.count** - https://localhost/v1/q21childshealthconditions/count
* **PUT q21childshealthconditions.id** - https://localhost/v1/q21childshealthconditions/{id}
* **PATCH q21childshealthconditions.id** - https://localhost/v1/q21childshealthconditions/{id}
* **GET q21childshealthconditions.id** - https://localhost/v1/q21childshealthconditions/{id}
* **DELETE q21childshealthconditions.id** - https://localhost/v1/q21childshealthconditions/{id}
* **POST q21childshealthconditions** - https://localhost/v1/q21childshealthconditions
* **PATCH q21childshealthconditions** - https://localhost/v1/q21childshealthconditions
* **GET q21childshealthconditions** - https://localhost/v1/q21childshealthconditions

### Q22ParentsHealthConditions

* **GET q22parentshealthconditions.count** - https://localhost/v1/q22parentshealthconditions/count
* **PUT q22parentshealthconditions.id** - https://localhost/v1/q22parentshealthconditions/{id}
* **PATCH q22parentshealthconditions.id** - https://localhost/v1/q22parentshealthconditions/{id}
* **GET q22parentshealthconditions.id** - https://localhost/v1/q22parentshealthconditions/{id}
* **DELETE q22parentshealthconditions.id** - https://localhost/v1/q22parentshealthconditions/{id}
* **POST q22parentshealthconditions** - https://localhost/v1/q22parentshealthconditions
* **PATCH q22parentshealthconditions** - https://localhost/v1/q22parentshealthconditions
* **GET q22parentshealthconditions** - https://localhost/v1/q22parentshealthconditions

### Q23IPAQ

* **GET q23ipaq.count** - https://localhost/v1/q23ipaq/count
* **PUT q23ipaq.id** - https://localhost/v1/q23ipaq/{id}
* **PATCH q23ipaq.id** - https://localhost/v1/q23ipaq/{id}
* **GET q23ipaq.id** - https://localhost/v1/q23ipaq/{id}
* **DELETE q23ipaq.id** - https://localhost/v1/q23ipaq/{id}
* **POST q23ipaq** - https://localhost/v1/q23ipaq
* **PATCH q23ipaq** - https://localhost/v1/q23ipaq
* **GET q23ipaq** - https://localhost/v1/q23ipaq

### Q3PhysicalAnthropometricMeasures

* **GET q3physicalandanthropometricmeasures.count** - https://localhost/v1/q3physicalandanthropometricmeasures/count
* **PUT q3physicalandanthropometricmeasures.id** - https://localhost/v1/q3physicalandanthropometricmeasures/{id}
* **PATCH q3physicalandanthropometricmeasures.id** - https://localhost/v1/q3physicalandanthropometricmeasures/{id}
* **GET q3physicalandanthropometricmeasures.id** - https://localhost/v1/q3physicalandanthropometricmeasures/{id}
* **DELETE q3physicalandanthropometricmeasures.id** - https://localhost/v1/q3physicalandanthropometricmeasures/{id}
* **POST q3physicalandanthropometricmeasures** - https://localhost/v1/q3physicalandanthropometricmeasures
* **PATCH q3physicalandanthropometricmeasures** - https://localhost/v1/q3physicalandanthropometricmeasures
* **GET q3physicalandanthropometricmeasures** - https://localhost/v1/q3physicalandanthropometricmeasures

### Q401FoodFrequency

* **GET q401ffq.count** - https://localhost/v1/q401ffq/count
* **PUT q401ffq.id** - https://localhost/v1/q401ffq/{id}
* **PATCH q401ffq.id** - https://localhost/v1/q401ffq/{id}
* **GET q401ffq.id** - https://localhost/v1/q401ffq/{id}
* **DELETE q401ffq.id** - https://localhost/v1/q401ffq/{id}
* **POST q401ffq** - https://localhost/v1/q401ffq
* **PATCH q401ffq** - https://localhost/v1/q401ffq
* **GET q401ffq** - https://localhost/v1/q401ffq

### Q402FoodHabitsandFeedingBehaviours

* **GET q402foodhabitsandfeedingbehaviors.count** - https://localhost/v1/q402foodhabitsandfeedingbehaviors/count
* **PUT q402foodhabitsandfeedingbehaviors.id** - https://localhost/v1/q402foodhabitsandfeedingbehaviors/{id}
* **PATCH q402foodhabitsandfeedingbehaviors.id** - https://localhost/v1/q402foodhabitsandfeedingbehaviors/{id}
* **GET q402foodhabitsandfeedingbehaviors.id** - https://localhost/v1/q402foodhabitsandfeedingbehaviors/{id}
* **DELETE q402foodhabitsandfeedingbehaviors.id** - https://localhost/v1/q402foodhabitsandfeedingbehaviors/{id}
* **POST q402foodhabitsandfeedingbehaviors** - https://localhost/v1/q402foodhabitsandfeedingbehaviors
* **PATCH q402foodhabitsandfeedingbehaviors** - https://localhost/v1/q402foodhabitsandfeedingbehaviors
* **GET q402foodhabitsandfeedingbehaviors** - https://localhost/v1/q402foodhabitsandfeedingbehaviors

### Q501PhysicalActivityForChildren

* **GET q501physicalactivityforchildren.count** - https://localhost/v1/q501physicalactivityforchildren/count
* **PUT q501physicalactivityforchildren.id** - https://localhost/v1/q501physicalactivityforchildren/{id}
* **PATCH q501physicalactivityforchildren.id** - https://localhost/v1/q501physicalactivityforchildren/{id}
* **GET q501physicalactivityforchildren.id** - https://localhost/v1/q501physicalactivityforchildren/{id}
* **DELETE q501physicalactivityforchildren.id** - https://localhost/v1/q501physicalactivityforchildren/{id}
* **POST q501physicalactivityforchildren** - https://localhost/v1/q501physicalactivityforchildren
* **PATCH q501physicalactivityforchildren** - https://localhost/v1/q501physicalactivityforchildren
* **GET q501physicalactivityforchildren** - https://localhost/v1/q501physicalactivityforchildren

### Q502PhysicalActivityandSedentaryHabits

* **GET q502physicalactivityandsedentaryhabits.count** - https://localhost/v1/q502physicalactivityandsedentaryhabits/count
* **PUT q502physicalactivityandsedentaryhabits.id** - https://localhost/v1/q502physicalactivityandsedentaryhabits/{id}
* **PATCH q502physicalactivityandsedentaryhabits.id** - https://localhost/v1/q502physicalactivityandsedentaryhabits/{id}
* **GET q502physicalactivityandsedentaryhabits.id** - https://localhost/v1/q502physicalactivityandsedentaryhabits/{id}
* **DELETE q502physicalactivityandsedentaryhabits.id** - https://localhost/v1/q502physicalactivityandsedentaryhabits/{id}
* **POST q502physicalactivityandsedentaryhabits** - https://localhost/v1/q502physicalactivityandsedentaryhabits
* **PATCH q502physicalactivityandsedentaryhabits** - https://localhost/v1/q502physicalactivityandsedentaryhabits
* **GET q502physicalactivityandsedentaryhabits** - https://localhost/v1/q502physicalactivityandsedentaryhabits

### Q503SleepingHabits

* **GET q503sleepinghabits.count** - https://localhost/v1/q503sleepinghabits/count
* **PUT q503sleepinghabits.id** - https://localhost/v1/q503sleepinghabits/{id}
* **PATCH q503sleepinghabits.id** - https://localhost/v1/q503sleepinghabits/{id}
* **GET q503sleepinghabits.id** - https://localhost/v1/q503sleepinghabits/{id}
* **DELETE q503sleepinghabits.id** - https://localhost/v1/q503sleepinghabits/{id}
* **POST q503sleepinghabits** - https://localhost/v1/q503sleepinghabits
* **PATCH q503sleepinghabits** - https://localhost/v1/q503sleepinghabits
* **GET q503sleepinghabits** - https://localhost/v1/q503sleepinghabits

### Q601ChildEatingBehaviour

* **GET q601childeatingbehaviour.count** - https://localhost/v1/q601childeatingbehaviour/count
* **PUT q601childeatingbehaviour.id** - https://localhost/v1/q601childeatingbehaviour/{id}
* **PATCH q601childeatingbehaviour.id** - https://localhost/v1/q601childeatingbehaviour/{id}
* **GET q601childeatingbehaviour.id** - https://localhost/v1/q601childeatingbehaviour/{id}
* **DELETE q601childeatingbehaviour.id** - https://localhost/v1/q601childeatingbehaviour/{id}
* **POST q601childeatingbehaviour** - https://localhost/v1/q601childeatingbehaviour
* **PATCH q601childeatingbehaviour** - https://localhost/v1/q601childeatingbehaviour
* **GET q601childeatingbehaviour** - https://localhost/v1/q601childeatingbehaviour

### Q602Autoperception

* **GET q602autoperception.count** - https://localhost/v1/q602autoperception/count
* **PUT q602autoperception.id** - https://localhost/v1/q602autoperception/{id}
* **PATCH q602autoperception.id** - https://localhost/v1/q602autoperception/{id}
* **GET q602autoperception.id** - https://localhost/v1/q602autoperception/{id}
* **DELETE q602autoperception.id** - https://localhost/v1/q602autoperception/{id}
* **POST q602autoperception** - https://localhost/v1/q602autoperception
* **PATCH q602autoperception** - https://localhost/v1/q602autoperception
* **GET q602autoperception** - https://localhost/v1/q602autoperception

### QFoodtracking

* **GET qfoodtrackings.count** - https://localhost/v1/qfoodtrackings/count
* **PUT qfoodtrackings.id** - https://localhost/v1/qfoodtrackings/{id}
* **PATCH qfoodtrackings.id** - https://localhost/v1/qfoodtrackings/{id}
* **GET qfoodtrackings.id** - https://localhost/v1/qfoodtrackings/{id}
* **DELETE qfoodtrackings.id** - https://localhost/v1/qfoodtrackings/{id}
* **POST qfoodtrackings** - https://localhost/v1/qfoodtrackings
* **PATCH qfoodtrackings** - https://localhost/v1/qfoodtrackings
* **GET qfoodtrackings** - https://localhost/v1/qfoodtrackings

## Gamification

### AgentReport

* **GET agentreports.count** - https://localhost/v1/agentreports/count
* **PUT agentreports.id** - https://localhost/v1/agentreports/{id}
* **PATCH agentreports.id** - https://localhost/v1/agentreports/{id}
* **GET agentreports.id** - https://localhost/v1/agentreports/{id}
* **DELETE agentreports.id** - https://localhost/v1/agentreports/{id}
* **POST agentreports** - https://localhost/v1/agentreports
* **PATCH agentreports** - https://localhost/v1/agentreports
* **GET agentreports** - https://localhost/v1/agentreports

### Badge

* **GET badges.count** - https://localhost/v1/badges/count
* **PUT badges.id** - https://localhost/v1/badges/{id}
* **PATCH badges.id** - https://localhost/v1/badges/{id}
* **GET badges.id** - https://localhost/v1/badges/{id}
* **DELETE badges.id** - https://localhost/v1/badges/{id}
* **POST badges** - https://localhost/v1/badges
* **PATCH badges** - https://localhost/v1/badges
* **GET badges** - https://localhost/v1/badges

### CustomizationItem

* **GET customizationitems.count** - https://localhost/v1/customizationitems/count
* **PUT customizationitems.id** - https://localhost/v1/customizationitems/{id}
* **PATCH customizationitems.id** - https://localhost/v1/customizationitems/{id}
* **GET customizationitems.id** - https://localhost/v1/customizationitems/{id}
* **DELETE customizationitems.id** - https://localhost/v1/customizationitems/{id}
* **POST customizationitems** - https://localhost/v1/customizationitems
* **PATCH customizationitems** - https://localhost/v1/customizationitems
* **GET customizationitems** - https://localhost/v1/customizationitems

### GamificationProfile

* **GET gamificationprofiles.count** - https://localhost/v1/gamificationprofiles/count
* **PUT gamificationprofiles.id** - https://localhost/v1/gamificationprofiles/{id}
* **PATCH gamificationprofiles.id** - https://localhost/v1/gamificationprofiles/{id}
* **GET gamificationprofiles.id** - https://localhost/v1/gamificationprofiles/{id}
* **DELETE gamificationprofiles.id** - https://localhost/v1/gamificationprofiles/{id}
* **POST gamificationprofiles** - https://localhost/v1/gamificationprofiles
* **PATCH gamificationprofiles** - https://localhost/v1/gamificationprofiles
* **GET gamificationprofiles** - https://localhost/v1/gamificationprofiles

### Mission

* **GET missions.count** - https://localhost/v1/missions/count
* **PUT missions.id** - https://localhost/v1/missions/{id}
* **PATCH missions.id** - https://localhost/v1/missions/{id}
* **GET missions.id** - https://localhost/v1/missions/{id}
* **DELETE missions.id** - https://localhost/v1/missions/{id}
* **POST missions** - https://localhost/v1/missions
* **PATCH missions** - https://localhost/v1/missions
* **GET missions** - https://localhost/v1/missions

### Question

* **GET questions.count** - https://localhost/v1/questions/count
* **PUT questions.id** - https://localhost/v1/questions/{id}
* **PATCH questions.id** - https://localhost/v1/questions/{id}
* **GET questions.id** - https://localhost/v1/questions/{id}
* **DELETE questions.id** - https://localhost/v1/questions/{id}
* **POST questions** - https://localhost/v1/questions
* **PATCH questions** - https://localhost/v1/questions
* **GET questions** - https://localhost/v1/questions

## Food

### FoodHabits

* **GET foodqs.count** - https://localhost/v1/foodqs/count
* **PUT foodqs.id** - https://localhost/v1/foodqs/{id}
* **PATCH foodqs.id** - https://localhost/v1/foodqs/{id}
* **GET foodqs.id** - https://localhost/v1/foodqs/{id}
* **DELETE foodqs.id** - https://localhost/v1/foodqs/{id}
* **POST foodqs** - https://localhost/v1/foodqs
* **PATCH foodqs** - https://localhost/v1/foodqs
* **GET foodqs** - https://localhost/v1/foodqs

## Missions

### Mission selection

* **GET observations.observations-severities.childId** - https://localhost/v1/observations/observations-severities/{childId}
* **GET observations.analyze-results.childId** - https://localhost/v1/observations/analyze-results/{childId}
* **POST observations.update-progress.missionId** - https://localhost/v1/observations/update-progress/{missionId}
* **POST observations.activate-mission.missionId** - https://localhost/v1/observations/activate-mission/{missionId}
* **POST observations.complete-mission.missionId** - https://localhost/v1/observations/complete-mission/{missionId}
* **GET observations.get-active-missions.childId** - https://localhost/v1/observations/get-active-missions/{childId}
* **GET observations.get-completed-missions.childId** - https://localhost/v1/observations/get-completed-missions/{childId}
* **GET observations.get-all-missions.childId** - https://localhost/v1/observations/get-all-missions/{childId}
* **GET observations.get-stratification.childId** - https://localhost/v1/observations/get-stratification/{childId}
* **POST observations.answer-question.childId** - https://localhost/v1/observations/answer-question/{childId}

### DSS

* **GET observations.get-questionnaires** - https://localhost/v1/observations/get-questionnaires
* **GET observations.get-week-questionnaires.childId** - https://localhost/v1/observations/get-week-questionnaires/{childId}

### Robot

* **GET robot-result.food-recognition.childId** - https://localhost/v1/robot-result/food-recognition/{childId}
* **POST robot-result.food-recognition** - https://localhost/v1/robot-result/food-recognition
* **POST robot-result** - https://localhost/v1/robot-result
* **GET robot-result.mission.childId** - https://localhost/v1/robot-result/mission/{childId}

### Educator Missions

* **POST educator-missions** - https://localhost/v1/educator-missions
* **GET educator-missions** - https://localhost/v1/educator-missions
* **GET educator-missions.missionId** - https://localhost/v1/educator-missions/{missionId}
* **PUT educator-missions.missionId** - https://localhost/v1/educator-missions/{missionId}
* **DELETE educator-missions.missionId** - https://localhost/v1/educator-missions/{missionId}
* **POST educator-missions.activate** - https://localhost/v1/educator-missions/activate
* **POST educator-missions.validate** - https://localhost/v1/educator-missions/validate
* **GET educator-missions.active.childId** - https://localhost/v1/educator-missions/active/{childId}
* **GET educator-missions.completed.childId** - https://localhost/v1/educator-missions/completed/{childId}
* **POST educator-missions.assign** - https://localhost/v1/educator-missions/assign
* **GET educator-missions.assign.childId** - https://localhost/v1/educator-missions/assign/{childId}

## Notification

### notifications.user

* **POST notifications.user.userId** - https://localhost/v1/notifications/user/{userId}

### notifications.pendingnotification

* **GET notifications.pendingnotification.userId** - https://localhost/v1/notifications/pendingnotification/{userId}

### notifications.deletetoken

* **DELETE notifications.deletetoken.userId** - https://localhost/v1/notifications/deletetoken/{userId}