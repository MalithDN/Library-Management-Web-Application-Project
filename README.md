# Web-Application-Project
#General Guidelines<br>
#The Library Management System is a comprehensive software solution designed for efficient library operations. It enables administrators to manage user <br>registrations, book entries, and member fines. <br>
#With features like book availability tracking and seamless integration, the system ensures a user-friendly and reliable tool for librarians to organize, monitor, <br>and maintain library resources effectively.<br>


Feature List
-------------------------------------------------------------------------------------------------------
Feature 1 – Login and User registration
❖ Library staff should be able to register with the system by providing their user ID, firstname, 
lastname, username, password, and email address.
      o Validation: Passwords must be more than 8 digits. Registration will be ignored if the password is less than 8 digits. Email and username need to be checked for existing registrations before submission, provided email also needs to validate over correct format. 
       o Validation: The user ID should be created in the 'U<BOOK_ID>' format only (e.g., U001). 
If the user sets another text format as the User ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).
❖ Other features should be inside the admin panel. Access to these features is granted only after logging in to the system. (Hint: PHP sessions can be used.)
❖ User details (user ID, firstname, lastname, username, password, email address) need to be updated individually once they are added to the system.
❖ Each user should log in to the system using their specific username and password registered with the system.
❖ User details need to be deleted and updated individually.
❖ User records should be visible in a table with columns for user ID, firstname, lastname, username, password, and email address.
❖ User should be able to logout from the system.
❖ Extra marks (optional) – You can use any hashing technique (SHA128, MD5…) to store passwords.
--------------------------------------------------------------------------------------------------------
Feature 2 – Books registration
❖ Library staff should be able to register books with specific details:
     o Book ID
     o Book Name
     o Book Category (A dropdown menu should be provided for category selection.)
      ▪ Validation: The Book ID should be created in the 'B<BOOK_ID>' format only (e.g., B001). If the user sets another text format as the Book ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).
❖ Library staff should be able to Update each book's details (Book ID, Book Name, Book Category) after adding it to the database.
❖ Library staff should be able to Delete each book record individually.
❖ Library staff should be able to Display each book record in a table with the following columns:
      o Book ID
      o Book Name
      o Book Category
-----------------------------------------------------------------------------------------------------------
Feature 3 – Book category registration
❖ Library staff should be able to register book categories with specific details:
      o Category ID
      o Category Name
      o Date Modified (system date-time of that instance being submitted to the system).
❖ Library staff should be able to Update each book category's details (Category ID, Category Name, Date Modified) after adding it to the system.
      o Validation: The Category ID should be created in the 'C<CATEGORY_ID>' format only (e.g., C001). If the user sets another text format as the Category ID, that record should not be submitted to the system. (Hint: Use Regular Expressions)
❖ Library staff should be able to Delete each book category record individually.
❖ Library staff should be able to Display each book category record in a table with the following columns:
      o Category ID
      o Category Name
      o Date Modified
-----------------------------------------------------------------------------------------------------------
Feature 4 – Library member registration (by library staff)
❖ Library staff should be able to register Library members with the system by providing the following details:
      o MemberID
      o Firstname
      o Lastname
      o Birthday
      o Email address
      ▪ Validation: Email address validation should ensure that the email is in a valid format (e.g., sample@mymail.com). The format of the email must be checked 
before submitting.
      ▪ Validation: The Member ID should be created in the 'M<MEMBER_ID>' format only (e.g., M001). If the user sets another text format as the Member ID, that 
record should not be submitted to the system. (Hint: Use Regular Expressions)
❖ Library staff should be able to Update user details (Member ID, Firstname, Lastname, Birthday, Email address) individually once they are added to the system.
❖ Library staff should be able to Delete each library member's details individually.
❖ Library staff should be able to Display each library member's record in a table with the following columns:
      o Member ID
      o Firstname
      o Lastname
      o Birthday
      o Email address
----------------------------------------------------------------------------------------------------------
Feature 5 – Book Borrow details.
❖ Library staff must be able to add borrow details to the system by providing the following information:
      o BorrowID
      o BookID
      o MemberID
      o Borrow status
      o Modified date (system date)
      o Borrow Status Update: If a library member borrows a book, the Borrow status should change to "borrowed"; otherwise, it should be set to "available" (use drop-down menu).
      ▪ Validation: The Borrow ID should be created in the 'BR<MEMBER_ID>' format only (e.g., BR001). If the user sets another text format as the Borrow ID, that 
record should not be submitted to the system. (Hint: Use Regular Expressions)
      ▪ Validation: The Book ID should be created in the 'B<BOOK_ID>' format only (e.g.,B001). If the user sets another text format as the Book ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).
      ▪ Validation: The Member ID should be created in the 'M<MEMBER_ID>' format only (e.g., M001). If the user sets another text format as the Member ID, that 
record should not be submitted to the system. (Hint: Use Regular Expressions)
❖ Library staff should be able to Update user borrow book details (Borrow ID, Book, Borrow status, Modified date) individually once added to the system.
❖ Library staff should be able to Delete each borrow book detail individually.
❖ Library staff should be able to Display each Borrow Book record in a table with the following columns:
      o BookID
      o Member who borrowed
      o Book Name
      o Borrow Status
      o Date Modified
-----------------------------------------------------------------------------------------------------
Feature 6 – Assign Fine for a user.
❖ Library staff should be able to assign fines for a library member by providing the following details:
      o FineID
      o MemberID
      o BookID
      o Fine amount in LKR
      o Date modified (system date and time).
❖ Library staff should be able to Update assigned fines by MemberID, fine amount in LKR, and date modified once added to the system.
      o Validation: The fine amount must be within the range of 2 LKR (minimum) to 500 LKR (maximum). Amounts outside this range will not be accepted.
❖ Library staff should be able to Delete each assigned fine detail individually.
❖ Library staff should be able to Display each "Assign Fine" record in a table with the following columns:
      o Fine ID
      o Member ID
      o Member Name
      o Book name related to relevant fine.
      o Fine amount in LKR
      o Date Modified
