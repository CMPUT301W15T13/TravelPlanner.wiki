# Use Cases  

### Use Case Name: A1 - Add Claim
**Participating Actors**: Claimant  
**Goal**:Create an expense claim  
**Trigger**: 
**Pre-condition**:  
**Post-Condition**: Empty claim made with unfinished flag
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**: US01.01.01
As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel.
**Open Issues**:  

**Basic Flow**:  
1.  Click an "Add Claim" button  
2.  Input all required field data  
3.  Submit the claim

**Exceptions**:  
2.  Claimant does not enter a claim name  
2.1  Visual display reminding the user to fill in the field


### Use Case Name: A2 - Record travel destinations
**Participating Actors**: Claimant
**Goal**:  Recording 
**Trigger**:  
**Pre-condition**:  Claim exists/Creating a claim
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  US01.02.01 - As a claimant, I want an expense claim to record one or more destinations of travel and an associated reason for travel to each destination.
**Open Issues**:  

**Basic Flow**:  
1. Claimant makes/edits a claim
2. Claimant presses on add Travel destination button
3. Claimant enters travel destination and description
4. Claimant presses Add button

**Exceptions**:  
1. Duplicate entry
2. Blank Travel Destination
3. Blank Description

### Use Case Name: A4 - Edit expense claim
**Participating Actors**: Claimant
**Goal**:  Modifying existing data
**Trigger**:  
**Pre-condition**:  Claim has been created beforehand, Claims can be viewed
**Post-Condition**: Claim has been modified and saved
**Qualities**:  
**Constraints**:  Claim his not been approved or submitted
**Includes**:  
**Extends**:  
**Notes**: US01.04.01
As a claimant, I want to edit an expense claim while changes are allowed.
**Open Issues**:  

**Basic Flow**:  
1. Claimant long clicks on an existing claim
2. Claimant selects "edit" on the UI Dialog options
3. Claimant edits the claim
4. Claimant presses "edit claim" button.

**Exceptions**:  
1. Claim name is removed (empty)
2. Claimant enters invalid date (end before start)

### Use Case Name: A5 - Delete expense claim
**Participating Actors**: Claimant
**Goal**:  Modifying existing data
**Trigger**:  
**Pre-condition**:  Claim has been created beforehand, Claims can be viewed
**Post-Condition**: Claim has been deleted
**Qualities**:  
**Constraints**:  Claim is not approved or submitted
**Includes**:  
**Extends**:  
**Notes**: US01.05.01
As a claimant, I want to delete an expense claim while changes are allowed.
**Open Issues**:  

**Basic Flow**:  
1. Claimant long clicks on an existing claim
2. Claimant selects "delete" on the UI Dialog options
3. Claimant Selects "Delete" on additional UI Dialog
4. Claim is deleted.

**Exceptions**:  
1.


### Use Case Name: A6 - Save claim data
**Participating Actors**: Claimant
**Goal**:  Save existing data
**Trigger**:  
**Pre-condition**:  Claim has been created beforehand
**Post-Condition**: Claim is saved
**Qualities**:  
**Constraints**: 
**Includes**:  
**Extends**:  
**Notes**: US01.06.01
As a claimant, I want entered information to be remembered, so that I do not lose data
**Open Issues**:  

**Basic Flow**:  
1. The claim is saved after every change to a claim (creation, edit, delete, addition of expense)

**Exceptions**:  
1. IO exceptions


### Use Case Name: B1 - List all expenses and show select attributes
**Participating Actors**: Claimant/Approver/SysAdmin(?)
**Goal**:  Display key claim details
**Trigger**:  On activity start
**Pre-condition**:  Claims exist
**Post-Condition**: Claim is shown in the ViewList
**Qualities**:  
**Constraints**: at least 1 claim has to exist
**Includes**:  
**Extends**:  
**Notes**: US02.01.01
As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts.
**Open Issues**:  

**Basic Flow**:  
1. The user logs in
2. The user is taken to the claim list activity
3. Each existing claim shows required information

**Exceptions**:  
1. No claims exist

### Use Case Name: B2 - Sort claims by date of travel
**Participating Actors**:  Claimant/Approver/SysAdmin(?)
**Goal**: Sort the claims by tag or date  
**Trigger**:  
**Pre-condition**: Claims exists
**Post-Condition**: Claims are sorted
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  US02.02.01
As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible.
**Open Issues**:  

**Basic Flow**:   
1. User logs in
2. User is taken to viewlist activity
7. Claims are automatically sorted by date

**Exceptions**:  
1. There is no claim in claim menu



### Use Case Name: 
**Participating Actors**: Claimant
**Goal**:  Editing/Deleting a claim
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1. Claimant opens the app  
2. Claimant logs in  
3. Claimant click on claim menu  
4. Claimant Long clicks on the pre-created Claim in claim menu  
5. Pop up option menu shows on the screen for Claimant to Choose either to Edit or Delete the Claim  
6. Claimant decides whether to Delete or Edit the Claim  
7.1.1. Claimant click on Edit, editing claim window opens and Claimant edits the claim  
7.1.2. Claimant click on ok button to finish editing claim and return to previous claim menu window  
7.2.1. Claimant click on Delete, the new pop up shows up to verify the user's action  
7.2.2. Claimant click on ok button to delete the claim  
7.2.3. The window now returns to the claim menu window after the deletion is complete  

**Exceptions**:  
2. Claimant login with invalid credentials  
4. There is no claim in claim menu  
5. Claimant chooses other options in the pop up option menu  
7.2.1. Claimant do not verify he's action to delete the claim  





### Use Case Name
**Participating Actors**: Claimant  
**Goal**: Adding or editing a tag to a claim   
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1. Claimant opens the app  
2. Claimant logs in  
3. Claimant click on claim menu  
4. Claimant long clicks on claim  
5. Claimant clicks on Edit option once long click pop up menu is visible  
6.1. Claimant edits tag  
6.2. Claimant adds tag if there is pre-existing tag on the claim  
7. Claimant click on ok button to finish editing  
8. Returns to the claim menu window  


**Exceptions**:  
2. Claimant logs in with invalid credentials  
4. There is no claim on claim menu  


### Use Case Name
**Participating Actors**: Claimant  
**Goal**: Create an expense item for a claim   
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1. Claimant opens the app  
2. Claimant logs in  
3. Claimant click on claim menu  

**Exceptions**:  
1.1  

### Use Case Name
**Participating Actors**: Claimant  
**Goal**: Edit or delete an expense item (note part of editing will be viewing) 
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  

### Use Case Name
**Participating Actors**: Claimant  
**Goal**: Add a photo receipt to an editable expense item
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1. <64K 

### Use Case Name
**Participating Actors**: Claimant  
**Goal**: View/edit/delete a receipt  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  

### Use Case Name
**Participating Actors**: Claimant  
**Goal**: Submit a claim for approval  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1. Incompleteness indicator

### Use Case Name
**Participating Actors**: Claimant   
**Goal**: View a returned or approved claim  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1    

### Use Case Name
**Participating Actors**: Approver  
**Goal**: View details of a submitted claim
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  

### Use Case Name
**Participating Actors**:Approver    
**Goal**: Return an expense claim  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  

### Use Case Name
**Participating Actors**: Approver   
**Goal**: Approve a submitted claim  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  


### Use Case Name
**Participating Actors**: Approver   
**Goal**: Comment a submitted claim    
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  


### Use Case Name
**Participating Actors**: Approver    
**Goal**: View the receipt of a submitted claim    
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1.  
2.  

**Exceptions**:  
1.1  

### Use Case Name: J1 - Login
**Participating Actors**: User  
**Goal**: Log in  
**Trigger**:  
**Pre-condition**:  
**Post-Condition**: 
**Qualities**:  
**Constraints**:  
**Includes**:  
**Extends**:  
**Notes**:  
**Open Issues**:  

**Basic Flow**:  
1. User opens the app  
2. Prompt user for account creation or selection  
3. Select pre-existing account  
4. Display account specific home screen

**Exceptions**:  
2. User can choose to be Approver  
3. Invalid account name  
3.1 Alert user to try again or create a new account  


# User Story Tests

## Expense Claims / Overall

### 01.01.01
_As a claimant, I want make an expense claim that records my name, a starting date of travel, and an ending date of travel._  
**1.** Test a regular name and a starting date preceding an end date is accepted  

    String name = "Matthew";
    Date startDate = new Date(100), endDate = newDate(120);
    Claim claim = new Claim(name, startDate, endDate);
    assertTrue("Claim is null", claim != null);
    assertTrue("Claim name is wrong", claim.getName().equals(name));
    assertTrue("Claim startDate is wrong", claim.getStartDate().equals(startDate));
    assertTrue("Claim name is wrong", claim.getEndDate().equals(endDate));


**2.** Test that you can't add an end date that occurs after the start date.  

    String name = nameEditText.getText().toString();
    Date startDate = startDatePicker.getDate(), endDate = endDatePicker.getDate();
    Claim claim = null;
    if(startDate > endDate){
        Toast.makeText(this, "Make the end date after start date", Toast.LENGTH_SHORT).show();
    } else {
        claim = new Claim(name, startDate, endDate);
    }
    assertTrue("Claim with improper dates was added", claim == null);

### 01.02.01
_As a claimant, I want an expense claim to record one or more destinations of travel and an associated reason for travel to each destination._  

    #

### 01.03.01
_As a claimant, I want to view an expense claim and its details._  

    #

### 01.04.01
_As a claimant, I want to edit an expense claim while changes are allowed._  

    #

### 01.05.01
_As a claimant, I want to delete an expense claim while changes are allowed._  

    #

### 01.06.01
_As a claimant, I want entered information to be remembered, so that I do not lose data._  

    #

## Expense Claims / Listing

### 02.01.01
_As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts._  

    #

### 02.02.01
_As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible._  

    #

## Expense Claims / Tags


### 03.01.01
_As a claimant, I want to give an expense claim one or more alphanumeric tags, so that claims can be organized by me into groups._  

    #

### 03.02.01
_As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag._  

    #

### 03.03.01
_As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags._  

    #


##Expense Items / Overall


### 04.05.01
_As a claimant, I want to view an expense item and its details._  
 
    #


## Expense Items / Listing

### 05.01.01
_As a claimant, I want to list all the expense items for a claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, whether there is a photographic receipt, and incompleteness indicator._  

    #

## Expense Items / Receipts

### 06.01.01
_As a claimant, I want to optionally take a single photograph of a receipt and attach the photograph to an editable expense item, so that there is supporting documentation for the expense item in case the physical receipt is lost._  

    #

### 06.02.01
_As a claimant, I want to view any attached photographic receipt for an expense item._

    #

### 06.03.01
_As a claimant, I want to delete any attached photographic receipt on an editable expense item, so that unclear images can be re-taken._  

    #

### 06.04.01
_As a sysadmin, I want each receipt image1 to 2 month file to be under 65536 bytes in size._

    #


### 07.01.01
_As a claimant, I want to submit an expense claim for approval, denoting the claim status as submitted, with no further changes allowed by me to the claim information (except the tags)._  

    #

### 07.02.01
_As a claimant, I want a visual warning when trying to submit an expense claim when there are fields with missing values or there are any incompleteness indicators on the expense items._  

    #

### 07.03.01
_As a claimant, I want a submitted expense claim that was not approved to be denoted by a claim status of returned, with further changes allowed by me to the claim information._  

    #

### 07.04.01
_As a claimant, I want a submitted expense claim that was approved to be denoted by a claim status of approved, with no further changes allowed by me to the claim information (except the tags)._  

    #

### 07.05.01
_As a claimant, I want to see the name of the approver and any comment(s) from the approver on a returned or approved claim._  

    #

##Expense Claims / Approval  

### 08.01.01
_As an approver, I want to view a list of all the expense claims that were submitted for approval, which have their claim status as submitted, showing for each claim: the claimant name, the starting date of travel, the destination(s) of travel, the claim status, total currency amounts, and any approver name._  

    #

### 08.02.01
_As an approver, I want the list of submitted expense claims to be sorted by starting date of travel, in order from oldest to most recent, so that older claims are considered first._  

    #

### 08.03.01
_As an approver, I want to view all the details of a submitted expense claim._  
  
    #

### 08.04.01
_As an approver, I want to list all the expense items for a submitted claim, in order of entry, showing for each expense item: the date the expense was incurred, the category, the textual description, amount spent, unit of currency, and whether there is a photographic receipt._  

    #

### 08.05.01
_As an approver, I want to view any attached photographic receipt for an expense item._  
  
    #


##Expense Claims / Offline


### 09.01.01
_As a claimant, I want to make and work on expense claims and items while offline, and push application and expense information online once I get connectivity._  
 
    #