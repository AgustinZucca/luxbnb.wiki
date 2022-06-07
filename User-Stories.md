# Spots

## Read

- As a user I can see spots.

## Create

- As a logged in user, I can create a new spot.

## Update

- As a logged in user, I can update my published spots.

## Delete

- As a logged in user, I can delete my published spots.

Acceptance Criteria:

- The main Spot Feed should list new spots.
- The list of spots should be easy to read and tell apart from one another. (spacing, font, formatting).
- Each spot should include a link to that spot single resource page (/spots/:spotId).
- There should be a button ("Host") in the nav side-bar.
- Upon submission, should redirect to the spot page.
- There should be an edit button in my own spot where I can access the edit features and also the delete.


# Reviews

## Read

- As a logged in user, I want to be able to read reviews on any spot.

## Create

- As a logged in user, I want to be able to create reviews on any spot that I have previosuly reserved.

## Update

- As a logged in user, I want to be able to update reviews I have previosuly created.

## Update

- As a logged in user, I want to be able to delete reviews I have previosuly created.


Acceptance Criteria
- At the bottom of the single spot page, there should be a container holding all of the reviews. 
- In this container we will have a form that lets the users create a review if and only if they have a booking in this spot.
- When I submit my review, it should show up at the top of the reviews container.

# Bookings

## Read

- As a logged in user, I should be able to see the spots I have booked.

## Create

- As a logged in user, I should be able to book a spot if the dates allow it.

## Delete

- As a logged in user, I should be able to delete a booking I made.


Acceptance Criteria
- A spot that is not mine should have a calendar to select dates and how many guest are planning on attending.
- In this container we will have a form that handles the submit and then creates a booking the database.
