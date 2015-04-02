## Code Documentation

 * Still needs work. Add code examples to model, controller classes.

## Code Base of Prototype

 * 89 Warnings. Many unused imports. Try, on your project right-click -> source -> clean up
 * Many unused variables. This is more worrisome. Definitely not clean code
 * AdapterView.getItemAtPosition(position) in ItemClickListeners for your ListViews will allow you to get the relevant Claim/ExpenseItem without worrying about any synchronization issues.
 * Instead of


        if (condition) {
             most of the code...
        } else {
             Toast.makeText(getActivity(), "Nope"));
        } // eg.  ExpenseListViewerFragment.editExpenseItem(),

   try this:

        if (!condition) {
             Toast.makeText(getActivity(), "Nope"));
             return;
        }

        most of the code...



## Test Cases

 * 8 errors in your tests :sob: 


### OOD

 * don't forget to update your UML!

## Refactoring

 * Some refactoring commits exist, but please document them on the wiki