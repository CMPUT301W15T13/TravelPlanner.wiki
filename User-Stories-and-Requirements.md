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
_Description_

    #

### 01.03.01
_Description_

    #

### 01.04.01
_Description_

    #

### 01.05.01
_Description_

    #

### 01.06.01
_Description_

    #

### 02.01.01
_Description_

    #

### 02.02.01
_Description_

    #

### 03.01.01
_Description_

    #

### 03.02.01
_Description_

    #

### 03.03.01
_Description_

    #

### 04.01.01
_Description_

    #

### 04.02.01
_Description_

    #

### 04.03.01
_Description_

    #

### 04.04.01
_Description_

    #

### 04.05.01
_Description_

    #

### 04.06.01
_Description_

    #


### 04.07.01
_Description_

    #

### 04.08.01
_Description_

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