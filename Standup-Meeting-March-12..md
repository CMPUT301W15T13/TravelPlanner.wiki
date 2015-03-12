Alex says looks cool.

Alex: 
has done: not much, decided to tell us feedback in Lab.
Will do: give us feedback (to follow), be available, and maybe have most of it marked by next thursday.
Note: The app will be demonstrated next Thursday. -- can't give full mark unti demo
No blockers

Edwin:
has done: tried to implement feedback, has some trouble, but 'tis all good,
will do: work on the back end, will help with UI
blockers: capstone project --> incapacitated unti Friday

Josh:
Has done: gone through code, imemented sorting for expense items, and expenseList tests (will be done by Frida)
Will do: more code for next time.
No blockers.

Matt:
Has done: wrote the activities for the claim, layouts and fragments. (Basically functional, refinement will come)
will do: Implement all activities and fragments for ExpenseItems, get as many US's functional as possible.
No blockers.

Ben: Working on test passing
will do: more back end work, can help anywhere really where needed
blocker is I have other projects due soon. But should be able to work a lot for Monday.

James: 
Has done: layouts for the expenseItems/backup stuff. Did work on activites, although not much. May branch and push
Will do: help with getting the tangible stuff going, so we have stuff to show. Even if we have to fake JSON stuff. Also we need to think about how we want to store everything.
Blocker: hard drive failed, took some time to restore it.


**Alex's Comments**

How he will mark it:

- keeps the rubric/description open as he goes
- has all issues and code offline for speed --> It's a long process
- Feedback will be judged by looking at issues with "Adressing" label
- Demo:
    go through the supposedly implemented User Stories and ensure they work
- Code:
    - need a consistent code convention
    - recommends linking to google's Java Code style guidelines (google search: google c
    - Then will check that our code consistently conforms
    - ** NOTE ** not in the rubrik. Still need to do!
    - Ensure UML is updated
    - When looking at code, he will literally look at every file in every package
    - Need comments/javadoc for EVERY class
    - Not too worried about licensing
    - Likes the folder business
    - For the models, he will look through that it seems reasonable, and check that it ines up with the UML.
    - So, make sure it all lines up.
    - We don't need to show implied attributes via aggregation
    - Recommends runtime exceptions
    - Exceptions need to match!
    - Code style! If-Else braces, spacing etc.
    - Will look through it in-depth during marking, but at a glance seems okay
    - Take out TODOs
    - Delete commented out code
    - Models should be stupid
    - Re: currency enum --> public, add getters and setters
    - Generate Javadoc --> get it built correctly
    - One introductory comment for each class, link to ticket numbers
       - need overall description, and example of how you might use it
- Tests:
    - wil look through tests, correlate them to the code and judge whether they test everything or not
    - Need comments in tests as well
    - add in test package a mock listener class -- with "public boolean called = false" and then an assertTrue("listener called", listener.called) --> something like that
    - Split up tests, unless they interact together --> as they are would make Alex confused
    - Test Coverage? --> Alex probably won't use any software for this
    - code coverage may not even mean anything -- better to have high level coverage related to User Stories
    - Safe: Write a few more tests than you think you need
    - Tests that fail? add a comment for Alex
- OOD:
    - UML updated
    - Design Patterns, any design patterns used need to be described with comments
    - MVC, Alex wants to make sure things fit properly into MVC categories
      - Put important methods at the top, comment where Android crap starts so Alex doesn't have to filter through unimportant stuff
      - some View code should be put into controllers
      - Login activity: Alex would expect a call to User Controller Login or something
      - Making an intent/starting an activity is fine for a view
      - checking a login should be in a controller
- Release Planning:
    - Make sure everything goes where it should in the milestones
Final note:
look at the marks, in many cases good is worth the same as Excellent...
- Goal is that we can go over it sunday and mark it ourselves



