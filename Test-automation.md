# Back-end

## Structure

The purpose of the unit-tests present in the back-end is to test the application layer containing the CQRS elements, and thus the business logic. 

The data used for unit testing come from mock repositories located in the unit test project. Those repositories are an implementation of the interfaces called by the CQRS action, but they don't rely on an external database. Instead they use mock data instantiated in the unit test themselves.

![testback](https://user-images.githubusercontent.com/107246311/175941546-ff62b66f-6c87-4ca5-8dae-1ce818256c2d.png)


## Purpose

the CQRS elements containing a single call to the infrastructure layer don't need to be tested as they do not contain business logic. There is a very little amount of business logic in DiiBot, most of it consist in the recovery of related element : for example during the deletion of a tag, the mention of the tag is deleted from the speakers that contain it.



# Front end

## Structure

## Purpose

