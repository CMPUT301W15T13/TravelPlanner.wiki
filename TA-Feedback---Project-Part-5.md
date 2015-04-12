##Code Base of Prototype

#### Good

 * all use cases at least sort of implemented
 * code is fairly clean
 * seem to have cleaned up most/all of the commented-out code
 * much of the important parts is split out from the android cruft

#### Holding you back from excellence

 * 5 unused imports warnings
 * ES not working : not all usecases complete
 * some controllery code in activities/fragments (eg. field validation).
 * descriptive exceptions
 * DataManager.isTesting isn't great. Read up a bit on dependency injection for testing to see a more elegant solution
 * still using indices instead of uuids


##Tangible Demo

#### Good

 * demo went very smoothly
 * well-rehearsed
 * almost exactly 7 minutes
 * had someone controlling the video


##Code Documentation

#### Misc

 * didn't compile properly?

#### Good

 * code examples
 * delivered to repo, linked from wiki
 * fairly extensive
 * easy to understand

#### Holding you back from excellence

 * some yelling in javadocs eg. "THIS IS CALLED WHEN WE ARE EDITING" :fearful: 


##Test Cases

#### Good

 * lots of tests, almost all passing
 * good coverage of models & user stories

#### Holding you back from excellence

 * some tests fail ExpenseItemOverallTest.testaddWrongCategory/Currency



##OOD

Make sure you review sequence diagrams before your final exam!!!

#### Good

 * class diagram: labels
 * class diagram: huge, but well organized
 * class diagram gives a decent idea of how the system is organized
 * mvcish
 * some design patterns

#### Holding you back from excellence

 * class diagram does not match code in all places (eg. Claim implements ExpenseClaim in your code, but not in your diagram).
 * class diagram: activities should not aggregate each other
 * UML Sequence diagram is tiny on the wiki
 * Sequence diagram: lifelines have multiple endings? They should only end once. This is like resurrecting something from the dead.
 * also you killed your user!!!
 * ClaimActivity, ClaimViewerFragment, ClaimFragmentNavigator and ExpenseViewerFragmetn all spontaneously begin existing in your sequence diagram. The LoginActivity can do this, but the rest of them should be created by earlier objects.
 * sequence diagram: some arrows are wrong. "Fill in required fields" should be coming from the user, not another fragment
 * sequence diagram: multiple return arrows in one spot
 * sequence diagram: no documentation on what scenario this describes
 * class diagram: generic relations should be labelled (eg. DataHelper & *AsyncTask)
 * class diagram: some aggregations should be compositions (eg. ExpenseItem composes Receipt)



##Addressing Feedback

#### Good

 * fixed lots of warnings
 * improved indentation amount
 * improved MVC somewhat

#### Holding you back from excellence

 * still using indices instead of uuids


##Refactoring

#### Misc

#### Good

 * wiki page lists several refactorings, with descriptions.

#### Holding you back from excellence

 * I would have liked commit ids on the wiki page as well
 * I wouldn't call suppressing warnings refactoring


##Power Use Tool

#### Good
 
 * documented and described in wiki


##Requirements Specification (new requirements)

#### Good

 * use cases in wiki
 * use cases link to test code
 * use cases link to user stories (as issues)
 * tests per user story :)

#### Holding you back from excellence

 * some tests not implemented (just a TODO comment).


##Tool Use of Git/Wiki/Issues

#### Misc

#### Good

 * good use of git and github

#### Holding you back from excellence

 * [#199](https://github.com/CMPUT301W15T13/TravelPlanner/issues/199) : you don't need a single ticket to gather all bugs together, it would
    be better to make a ticket for each bug, and put the bugs label on them.
    If needed, you could add a part5-cleanup label or something too.


##Video Demo

#### Good

 * promotional video linked from wiki
 * exciting transitions
 * CHANGING LIVES