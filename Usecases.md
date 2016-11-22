# Usecases for the domain
I know there are many possible things that can happen in the Domain. My usescases aim bounded set of usecases.
The final purpose of the software is to let a manager see automated reports on how much of business's capacity is loaded work during the month.

To know that I need to log each training session into the system. So when client is on site and having a training - receptionist tracks that into the system.  

## Accounts
### As a guest I want to log in into the system
Since only receptionist has rights to work in the system, I want to protect data with some signing-in process.

### As a receptionist I want to track a new membership card
The card creation is part of the different context and is not designed in this software. 
Receptionist adds real issued membership cards to the system (trusting to the card information). The validation of the card is not included in this system. 

### As a receptionist I want to see all active membership cards
Receptionist can see all added cards and the state of each card (date of adding and remaining trainings). 

## Business capacities
### As a receptionist I want to add a room (business capacity) to the system
There are few rooms in the building. Receptionist adds those room into the system for tracking it's usage and for later performance reporting for each room.
Each room has a capacity by design (some rooms are dedicated to personal training and others are for a simultaneous training of many clients). 

### As a receptionist I want to remove a room from the system
If room won't be used anymore for conducting trainings, then receptionist will remove it from the system.

## Training sessions
### As a receptionist I want to log a membership card usage (when a client starts a training session)
When a Client comes to the Gym is is allowed to occupy the room by using his membership card. Each training session will reduce the balance of the card. If no sessions is left on the card then Client is not allowed to conduct a training session.

Also each training has some attributes I want to track: which room was occupied and at which time.


## Reporting
### As a receptionist I want to download a monthly report (how much membership cards are added\expired\active and how much of capacity was loaded with work)
To see how often each room was occupied by clients and how well the Gym's capacity are loaded with work Receptinists prints monthly reports.
