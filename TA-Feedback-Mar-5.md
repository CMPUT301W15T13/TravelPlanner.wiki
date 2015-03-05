### Code Base of Prototype

 * commit logs look good! Making tests pass  is awesome
 * MVC folders is kinda nice
 * not sure that ClaimDateSorter should be in the Controllers package. Maybe Models
 * ClaimListSingleton should probably be a model, too
 * a few things in surprising places. If you want to use folders like that, which is nice,
 be careful not to put things where they don't belong. You can always have classes that aren't in one of the MVC folders.
 * permission checking things should occur in controllers, not models. Your models should be dumb data receptacles. (Some validation etc. is good, but permissions are probably too much)
 * If you have to correlate user ids with data (eg. approverComments in Claim), then you should make a UserID type that subclasses string or something. Otherwise, I can write something like addComment(user.getID(), "this is the comment") when it should be addComment("this is the comment", user.getID()). If you have a UserID type, the compiler would notice and stop you. It would also mean that this code becomes more self-documenting.
 * repeated code is kinda bad. Instead of (this code is repeated often)

		if ((description == null || description.trim().isEmpty()  ))
			{
			        throw new InvalidFieldEntryException("Travel Description is null or empty");
			}
    you could write this:

               EmptyFieldException.throwIfEmpty(description, "Travel Description");

    or this:

               new UserInput(description, "Travel Description").throwIfEmpty();

  * another example of code that could be helpful to you (in your current architecture) Claim.throwExceptionIfNotEditable();
  * nested ifs are bad. hard to read, hard to maintain. You can avoid many of them by bailing early when there is an error condition. (We can look at Claim.addTravelDestination, ExpenseItemList together to demonstrate this and the above change.
  * your listener implementation is done in such a way that listeners cannot know what data has been updated. What if I'm listening to 10 things?
  * use [Enum](http://docs.oracle.com/javase/tutorial/java/javaOO/enum.html) instead of int (ClaimStatus)
  * Currency/CurrencyEnum. Why is amount a part of CurrencyEnum?
  * I can't go to the same place twice on one trip? Eg. Edmonton -> New York -> San Fransisco -> New York -> Edmonton

### Code Documentation

 * There is a little documentation, but you need more.

### OOD

 * seems mostly good, there are a few pieces of code I would move around (outlined above)
 * don't forget to update your UML!

### Test Cases

You seem to be off to a good start here. Make sure that you have good test coverage of not just use cases but also unit tests for your models/controllers/etc..