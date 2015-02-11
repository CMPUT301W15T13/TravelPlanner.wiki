**Expense Claim**: A container for the expense items. Each expense claim is used to track all of the expenses that a user incurs over the course of a single trip. The expense claim is what is sent for approval for the sake of reimbursement.  
**User**:  Anyone using the app.  
**Claimant**:  A _user_ who is creating and  submitting one or more _expense claims_  
**Claim Status**:  The current state of a claim which denotes what permissions the user has in terms of editing, as well as where it is in it's lifecycle. Could be In progress, Submitted, Returned and Approved.  
**Tag**:  An alphanumeric method of claim organization. Allows the users to find and sort the expense claims by these tags.  
**Expense Item**:  An expense the claimant has incurred on the trip. This includes the price, the currency and details about the expense such as category and date. Optionally the user can add an image of a receipt as verification for an approver.      
**Incompleteness Indicator**: A _flag_ that indicates that their is further work to be done on that claim.  
**Sysadmin**: A management _user_ for the application.   
**Submitted**:  The _claim status_ that denotes a claim that has been set for review but still pending.  
**Approved**:  The _claim status_ that denotes a claim that has been submitted and accepted by an _approver_.  
**Returned**:  The _claim status_ that denotes a claim that has been submitted, but needs further edits as it was not _approved_.  
**Approver**:  A _user_ who manages the submitted claims, and can return them as either _returned_ or _approved_  

