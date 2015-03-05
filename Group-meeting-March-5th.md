Progress towards part4  

TA feedbacks  

Stand-up talking  

Alex = I've done some reading from our work  
       I will be able to answer questions and no blockers  
       Happy to see the commit log saying passed test. I do look at the codes.  

Matthew = Missed the last meeting but will be here from now on  
          Fixed some test cases and wrote the codes to work. Alex is happy to see this.  
          Also started on layouts and will continue working on it. No blocking on implementation. No blockers  

Ben = Basically trying to pass tests, and will continue to do this.  
      Also some other codes. No blockers  

Edwin = I worked on main codes, also started on currency class.  
        No relative blockers. I will start addressing TA feedbacks and will write some codes.  

James = I find myself confident on what to do next. Had meeting on Tuesday to address this issue.  
        We splitted into 2 small teams to do different tasks. Hopefully by the next Thursday we have  
        concrete works so we can get some direct feedbacks.  

Ji Hwan = I find confident on what to do now. Hopefully our small groups can get into some meeting and discuss.  

This is big problem when people are splitted into groups and we can't integrate our works together  

Key to this work is to integrate our work once we have everything done.  

""TA feedbacks Code Base of Prototype""

I like the MVC folders and how it is organized, but some other codes will not belong to MVC so do not put codes into MVC folders that are not MVC.  

Go back over everything and differentiate between Model, View, Controller.  

Permission checking, whether it is editible or such, probably belongs to Controller since it can determine whether it is editable or not.  

We can also have duplicate Models for a Controller?  

Approver comments in Claim maps from string to string, but what are the keys, it is user id but it is hard to tell.  

String to String is not very descriptive so make another attribute?

Repeated codes is not really good.  

We can just make it into one line and just trim it down, it is easier to read.  

So anytime when we are writing the exception over and over again, just put it in a method and put it in there  

There are many ifs and ifelses, So we should make a method which can deal all the cases, these nested things are hard to read.  

Listener implementation is good, Listener can be updated as Claim is updated. Maybe we can implement upddating a Listener when we update multiple Claims.  

Enum in currency can have conflicts.  

Check for duplicates and destination, if I travel edmonton but description is home, then we should get exceptions.  

Need more documentation.  

Documents should explain what it does and what it represents, when to use, etc.  

Update UML, not a rush but should be done by the end of the projects.  

