# Database Schema

## Users

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| username | varchar | Not Null, Unique, 30 chars or less |
| email | varchar | Not Null, Unique, 50 chars or less |
| bio | text | Nullable |
| hashedPassword | string | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* SQLAlchemy `hasMany` `Swipes` association.
* SQLAlchemy `hasMany` `Meetings` association.
* SQLAlchemy `hasMany` `Messages` association.

***

## Swipes

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| userId | integer | Foreign Key, Not Null |
| movieId | integer | Not Null |
| answer | Integer | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `userId` references `Users` table.
* SQLAlchemy `hasMany` `Users` association.
* SQLAlcehmy `belongsTo` `Movies` association.
***

## Movies

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| title | varchar | Not Null |
| synopsis | text | Not Null |
| movieArt | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* SQLAlchemy `belongsTo` `Swipes` association.

***

## Friends

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| friend1Id | integer | Foreign Key, Not Null |
| friend2Id | integer | Foreign Key, Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `friend1Id` references `Users` table.
* `friend2Id` references `Users` table.

## Messages

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| requesterId | integer | Foreign Key, Not Null |
| meetingId | integer | Foreign Key, Not Null |
| body | text | Not Null |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `requesterId` references `Users` table.
* `meetingId` references `Meeting` table.
* SQLAlchemy `belongsTo` `Meetings` association.

***
## Meetings

| Attribute Name | Attribute Type | Constraints
|---|---|---|
| id | integer | Primary Key, Not Null |
| requestedId | integer | Foreign Key, Not Null |
| active | boolean | Not Null, default: false |
| createdAt | datetime | Not Null |
| updatedAt | datetime | Not Null |

### Model Associations:
* `requestedId` references `Users` table.

***
## Visual Aid
![Schema](https://i.postimg.cc/W1zgxsLC/moviematch-Schema.png)
***