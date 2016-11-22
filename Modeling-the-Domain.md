Using Usecases list from previous [page](https://github.com/lezhnev74/gym-software/wiki/Usecases) I will model the core entities and Value objects.

# Value Objects
So value objects are some containers for data which can have built-in behaviours. 
After evaluating the usecases I came up with some Value Objects:

## Email
This VO is to pass emails. Email will be used as a login of receptionists accounts.

## Client
I will not store clients as entities, but I want to know which client owns membership cards. So Client is an aggregate for first/last names and phone.

## Date
To track membership card usages I need dates. So I will use a special object for that.

## DateRange
This object represents some range of dates. It is used in training sessions and in reporting.

## Training Session
This object represents a concept of a training session. It has a client, a room, and time boundaries.

## Report
This object models the subset of training session which had taken place before the report has been created.
It has date range and conducted sessions.

# Entities
Here I will describe things I will consider unique within the system and what data each of them has.

## Receptionist
This model has unique ID and it has Email and Password to be authenticated.

## Membership Card
This model has information about prepaid training sessions, remaining training sessions and an owner.

## Room
This model describes physical rooms in Gym building where people can conduct training.
This model also contains information about all training sessions that took place in it.
 
