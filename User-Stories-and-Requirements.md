# Use Cases  

### Use Case Name
**Participating Actors**:  
**Goal**:  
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
**Participating Actors**:  
**Goal**:  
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
**Participating Actors**:  
**Goal**:  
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

# User Story Tests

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

### 02.01.01
_As a claimant, I want to list all my expense claims, showing for each claim: the starting date of travel, the destination(s) of travel, the claim status, tags, and total currency amounts._  

    #

### 02.02.01
_As a claimant, I want the list of expense claims to be sorted by starting date of travel, in order from most recent to oldest, so that ongoing or recent travel expenses are quickly accessible._  

    #

### 03.01.01
_As a claimant, I want to give an expense claim one or more alphanumeric tags, so that claims can be organized by me into groups._  

    #

### 03.02.01
_As a claimant, I want to manage my personal use of tags by listing the available tags, adding a tag, renaming a tag, and deleting a tag._  

    #

### 03.03.01
_As a claimant, I want to filter the list of expense claims by tags, to show only those claims that have at least one tag matching any of a given set of one or more filter tags._  

    #

### 04.01.01
_As a claimant, I want to make one or more expense items for an expense claim, each of which has a date the expense was incurred, a category, a textual description, amount spent, and unit of currency._  

    #

### 04.02.01
_As a claimant, I want the category for an expense item to be one of air fare, ground transport, vehicle rental, private automobile, fuel, parking, registration, accommodation, meal, or supplies._

    #

### 04.03.01
_As a claimant, I want the currency for an expense amount to be one of CAD, USD, EUR, GBP, CHF, JPY, or CNY._  

    #

### 04.04.01
_As a claimant, I want to manually flag an expense item with an incompleteness indicator, even if all item fields have values, so that I am reminded that the item needs further editing._  

    #

### 04.05.01
_As a claimant, I want to view an expense item and its details._  
 
    #

### 04.06.01
_As a claimant, I want to edit an expense item while changes are allowed._

    #


### 04.07.01
_As a claimant, I want to delete an expense item while changes are allowed._

    #

### 04.08.01
_As a claimant, I want the entry of an expense item to have minimal required navigation in the user interface._

    #

### 05.01.01
_Description_

    #

### 06.01.01
_Description_

    #

### 06.02.01
_Description_

    #

### 06.03.01
_Description_

    #

### 06.04.01
_Description_

    #


### 07.01.01
_Description_

    #

### 07.02.01
_Description_

    #

### 07.03.01
_Description_

    #

### 07.04.01
_Description_

    #

### 07.05.01
_Description_

    #

### 08.01.01
_Description_

    #

### 08.02.01
_Description_

    #

### 08.03.01
_Description_

    #

### 08.04.01
_Description_

    #

### 08.05.01
_Description_

    #

### 08.06.01
_Description_

    #

### 08.07.01
_Description_

    #

### 08.08.01
_Description_

    #

### 09.01.01
_Description_

    #