# Design Patterns 

## What is a design pattern 

Reusable solutions to bigger problems that one method will not solve. Design patterns can have multiple purposes and can be recalled whenever is needed being able to store and use multiple classes or methods that join for one task improving maintainability. 

## Creational Patterns 

Both patterns I have used are creational patterns, help to collect objects to hold and reduce the total objects required  

## Singleton 

Singleton is one of the most used and basic forms of design patterns used everywhere and recalled the most. A singleton is a class that only ever exists once no matter who many times you call it; only 1 instance can exist at once by recalling the same instance and making the constructor private, so no new objects can be created. No matter how many times you make new objects of a singleton, they will all share the same brain/storage unit allowing you to access the same data no matter the location and timing.  In my project this pattern is used as a Game Manager storing all important data such as the party, turns, and opponent as it can store classes within the class. 

## Factory 

Factory class is the solution for a problem requiring different objects to be created relating to the user's decision without requiring the manual calling of the constructors. This pattern purpose is when you are unsure of the class requiring to be called so instead of a switch statement you can reconnect them all into one class which will manually call this for you, keeping all classes centralised and focused in one spot for maintenance and any new classes can be simply added whenever. Within my project this pattern is used as the Party creation class named "HumanFactory", this is used for the creation of the party when starting a new game or viewing the descriptions of each possible character, as it stores each character class that can be called when requested based on the user's choice. 