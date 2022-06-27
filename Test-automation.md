# Back-end

## Purpose

The purpose of the unit-tests present in the back-end is to test the application layer containing the CQRS elements, and thus the business logic.

The CQRS elements containing a single call to the infrastructure layer don't need to be tested as they do not contain business logic. There is a very little amount of business logic in the bot, the most of it consists in the recovery of related element : for example during the deletion of a tag, the mention of the tag is deleted from the speakers that contain it.

## Structure

The data used for unit testing come from the mocked services located in the unit test project. Those services are specific implementation of the interfaces called by the CQRS action, but they don't rely on an external database. Instead they use mock data instantiated in the unit test themselves.
The Command and Query handlers are instantiated in the unit tests with the specific mocked services.

The regular services are unaffected by the unit tests.

![testback](https://user-images.githubusercontent.com/107246311/175941777-5ae1f2e8-a086-4b2c-a194-7f972d6fff9c.png)


# Front end

## Purpose

The front end tests purpose is to test the service part of the features components. They make sure that the methods of the services return the expected data. The front end does not handle business logic so the tests are limited.

## Structure

Jasmine is used to test the front end.

While the .ts file use the regular service, a mocked version of the service is implemented and used inside of the component, in the spec.ts file.

![frontest drawio](https://user-images.githubusercontent.com/107246311/175950451-cb02e758-b4c9-4e2a-9511-aadaf5e7ecf2.png)


