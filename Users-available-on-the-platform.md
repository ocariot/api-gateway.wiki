## Introduction

There are six user types defined in the context of OCARIoT, they are: Admin, Application, Child, Educator, Family and Health Professional. Below you will be given more details about the scope each of these has about each feature available on the platform.

## Admin

| Resource            | Scope |
| ------------------- | ------ |
| users               | users:delete, users:resetPassword |
| educators           | educators:create, educators:read, educators:readAll, educators:update, educators:delete |
| families            | families:create, families:read, families:readAll, families:update, families:delete |
| children            | children:create, children:read, children:readAll, children:update, children:delete |
| healthprofessionals | healthprofessionals:create, healthprofessionals:read, healthprofessionals:readAll, healthprofessionals:update, healthprofessionals:delete |
| applications        | applications:create, applications:read, applications:readAll, applications:update, applications:delete |
| institutions        | institutions:create, institutions:read, institutions:readAll, institutions:update, institutions:delete |
| questionnaires      | questionnaires:read |
| foodrecord          | foodrecord:read |
| physicalactivities  | physicalactivities:read |
| sleep               | sleep:read |
| measurements        | measurements:read |
| environment         | environment:read |
| missions            | missions:read |
| gamificationprofile | gamificationprofile:read |
| notifications       | notifications:create |

## Application

| Resource            | Scope |
| ------------------- | ------ |
| applications        | applications:read |
| institutions        | institutions:read, institutions:readAll |
| questionnaires      | questionnaires:create, questionnaires:read |
| foodrecord          | foodrecord:create, foodrecord:read |
| physicalactivities  | physicalactivities:create, physicalactivities:read, physicalactivities:update, physicalactivities:delete |
| sleep               | sleep:create, sleep:read, sleep:update, sleep:delete |
| measurements        | measurements:create, measurements:read, measurements:delete |
| environment         | environment:create, environment:read, environment:update, environment:delete |
| missions            | missions:create, missions:read, missions:update, missions:delete |
| gamificationprofile | gamificationprofile:create, gamificationprofile:read, gamificationprofile:update, gamificationprofile:delete |
| external            | external:sync |

## Child

| Resource            | Scope |
| ------------------- | ------ |
| children            | children:read |
| institutions        | institutions:read |
| questionnaires      | questionnaires:create, questionnaires:read |
| foodrecord          | foodrecord:create, foodrecord:read |
| physicalactivities  | physicalactivities:create, physicalactivities:read |
| sleep               | sleep:create, sleep:read |
| measurements        | measurements:create, measurements:read |
| environment         | environment:read |
| missions            | missions:read |
| gamificationprofile | gamificationprofile:read, gamificationprofile:update |
| external            | external:sync |
| notifications       | notifications:create |

## Educator

| Resource            | Scope |
| ------------------- | ------ |
| children            | children:read, children:readAll |
| educators           | educators:read, educators:update |
| childrengroups      | childrengroups:create, childrengroups:read, childrengroups:update, childrengroups:delete |
| institutions        | institutions:read, institutions:readAll, institutions:update |
| questionnaires      | questionnaires:create, questionnaires:read, questionnaires:update, questionnaires:delete |
| foodrecord          | foodrecord:create, foodrecord:read, foodrecord:update, foodrecord:delete |
| physicalactivities  | physicalactivities:create, physicalactivities:read, physicalactivities:update, physicalactivities:delete |
| sleep               | sleep:create, sleep:read, sleep:update, sleep:delete |
| measurements        | measurements:create, measurements:read, measurements:delete |
| environment         | environment:read |
| missions            | missions:read |
| gamificationprofile | gamificationprofile:read |
| external            | external:sync |
| notifications       | notifications:create |

## Family

| Resource            | Scope |
| ------------------- | ------ |
| children            | children:read |
| families            | families:read, families:update |
| institutions        | institutions:read |
| questionnaires      | questionnaires:create, questionnaires:read, questionnaires:update, questionnaires:delete |
| foodrecord          | foodrecord:create, foodrecord:read, foodrecord:update, foodrecord:delete |
| physicalactivities  | physicalactivities:create, physicalactivities:read, physicalactivities:update, physicalactivities:delete |
| sleep               | sleep:create, sleep:read, sleep:update, sleep:delete |
| measurements        | measurements:create, measurements:read, measurements:delete |
| environment         | environment:read |
| missions            | missions:read |
| gamificationprofile | gamificationprofile:read |
| external            | external:sync |
| notifications       | notifications:create |

## Health Professional

| Resource            | Scope |
| ------------------- | ------ |
| children            | children:read, children:readAll |
| healthprofessionals | healthprofessionals:read, healthprofessionals:update |
| childrengroups      | childrengroups:create, childrengroups:read, childrengroups:update, childrengroups:delete |
| institutions        | institutions:read, institutions:readAll, institutions:update |
| questionnaires      | questionnaires:read |
| foodrecord          | foodrecord:read |
| physicalactivities  | physicalactivities:read |
| sleep               | sleep:read |
| measurements        | measurements:read |
| environment         | environment:read |
| missions            | missions:read |
| gamificationprofile | gamificationprofile:read |
| external            | external:sync |
| notifications       | notifications:create |