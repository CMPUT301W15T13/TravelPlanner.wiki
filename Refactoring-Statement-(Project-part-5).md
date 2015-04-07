---
###Refactoring Implemented since Project Part 4 _Aided by the JDeodorant tool_###
---

- 2 methods in TravelItineraryList numberOfDestinations() and size() returned the same value and were implemented identically. The size method was removed because it is less descriptive, and all uses of the method were replaced with numberOfDestinations().