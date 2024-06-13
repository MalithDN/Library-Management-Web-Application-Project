<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Library Management System - Project Guidelines</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            line-height: 1.6;
        }
        h1, h2, h3, h4, h5, h6 {
            color: #333;
        }
        ul {
            list-style-type: none;
            padding: 0;
        }
        li::before {
            content: "❖ ";
            color: #333;
        }
        code {
            background-color: #f4f4f4;
            padding: 2px 4px;
            border-radius: 4px;
        }
    </style>
</head>
<body>

<h1>Web-Application-Project</h1>
<h2>General Guidelines</h2>
<p>The Library Management System is a comprehensive software solution designed for efficient library operations. It enables administrators to manage user registrations, book entries, and member fines. With features like book availability tracking and seamless integration, the system ensures a user-friendly and reliable tool for librarians to organize, monitor, and maintain library resources effectively.</p>

<h2>Feature List</h2>
<hr>
<h3>Feature 1 – Login and User Registration</h3>
<ul>
    <li>Library staff should be able to register with the system by providing their user ID, firstname, lastname, username, password, and email address.
        <ul>
            <li>Validation: Passwords must be more than 8 digits. Registration will be ignored if the password is less than 8 digits. Email and username need to be checked for existing registrations before submission, provided email also needs to validate over correct format.</li>
            <li>Validation: The user ID should be created in the '<code>U&lt;USER_ID&gt;</code>' format only (e.g., U001). If the user sets another text format as the User ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
        </ul>
    </li>
    <li>Other features should be inside the admin panel. Access to these features is granted only after logging in to the system. (Hint: PHP sessions can be used.)</li>
    <li>User details (user ID, firstname, lastname, username, password, email address) need to be updated individually once they are added to the system.</li>
    <li>Each user should log in to the system using their specific username and password registered with the system.</li>
    <li>User details need to be deleted and updated individually.</li>
    <li>User records should be visible in a table with columns for user ID, firstname, lastname, username, password, and email address.</li>
    <li>User should be able to logout from the system.</li>
    <li>Extra marks (optional) – You can use any hashing technique (SHA128, MD5…) to store passwords.</li>
</ul>
<hr>
<h3>Feature 2 – Books Registration</h3>
<ul>
    <li>Library staff should be able to register books with specific details:
        <ul>
            <li>Book ID</li>
            <li>Book Name</li>
            <li>Book Category (A dropdown menu should be provided for category selection.)</li>
            <li>Validation: The Book ID should be created in the '<code>B&lt;BOOK_ID&gt;</code>' format only (e.g., B001). If the user sets another text format as the Book ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
        </ul>
    </li>
    <li>Library staff should be able to update each book's details (Book ID, Book Name, Book Category) after adding it to the database.</li>
    <li>Library staff should be able to delete each book record individually.</li>
    <li>Library staff should be able to display each book record in a table with the following columns:
        <ul>
            <li>Book ID</li>
            <li>Book Name</li>
            <li>Book Category</li>
        </ul>
    </li>
</ul>
<hr>
<h3>Feature 3 – Book Category Registration</h3>
<ul>
    <li>Library staff should be able to register book categories with specific details:
        <ul>
            <li>Category ID</li>
            <li>Category Name</li>
            <li>Date Modified (system date-time of that instance being submitted to the system).</li>
            <li>Validation: The Category ID should be created in the '<code>C&lt;CATEGORY_ID&gt;</code>' format only (e.g., C001). If the user sets another text format as the Category ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
        </ul>
    </li>
    <li>Library staff should be able to update each book category's details (Category ID, Category Name, Date Modified) after adding it to the system.</li>
    <li>Library staff should be able to delete each book category record individually.</li>
    <li>Library staff should be able to display each book category record in a table with the following columns:
        <ul>
            <li>Category ID</li>
            <li>Category Name</li>
            <li>Date Modified</li>
        </ul>
    </li>
</ul>
<hr>
<h3>Feature 4 – Library Member Registration (by library staff)</h3>
<ul>
    <li>Library staff should be able to register library members with the system by providing the following details:
        <ul>
            <li>Member ID</li>
            <li>Firstname</li>
            <li>Lastname</li>
            <li>Birthday</li>
            <li>Email address
                <ul>
                    <li>Validation: Email address validation should ensure that the email is in a valid format (e.g., sample@mymail.com). The format of the email must be checked before submitting.</li>
                    <li>Validation: The Member ID should be created in the '<code>M&lt;MEMBER_ID&gt;</code>' format only (e.g., M001). If the user sets another text format as the Member ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
                </ul>
            </li>
        </ul>
    </li>
    <li>Library staff should be able to update user details (Member ID, Firstname, Lastname, Birthday, Email address) individually once they are added to the system.</li>
    <li>Library staff should be able to delete each library member's details individually.</li>
    <li>Library staff should be able to display each library member's record in a table with the following columns:
        <ul>
            <li>Member ID</li>
            <li>Firstname</li>
            <li>Lastname</li>
            <li>Birthday</li>
            <li>Email address</li>
        </ul>
    </li>
</ul>
<hr>
<h3>Feature 5 – Book Borrow Details</h3>
<ul>
    <li>Library staff must be able to add borrow details to the system by providing the following information:
        <ul>
            <li>Borrow ID</li>
            <li>Book ID</li>
            <li>Member ID</li>
            <li>Borrow status</li>
            <li>Modified date (system date)</li>
            <li>Borrow Status Update: If a library member borrows a book, the Borrow status should change to "borrowed"; otherwise, it should be set to "available" (use drop-down menu).
                <ul>
                    <li>Validation: The Borrow ID should be created in the '<code>BR&lt;BORROW_ID&gt;</code>' format only (e.g., BR001). If the user sets another text format as the Borrow ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
                    <li>Validation: The Book ID should be created in the '<code>B&lt;BOOK_ID&gt;</code>' format only (e.g., B001). If the user sets another text format as the Book ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
                    <li>Validation: The Member ID should be created in the '<code>M&lt;MEMBER_ID&gt;</code>' format only (e.g., M001). If the user sets another text format as the Member ID, that record should not be submitted to the system. (Hint: Use Regular Expressions).</li>
                </ul>
            </li>
        </ul>
    </li>
    <li>Library staff should be able to update user borrow book details (Borrow ID, Book ID, Borrow status, Modified date) individually once added to the system.</li>
    <li>Library staff should be able to delete each borrow book detail individually.</li>
    <li>Library staff should be able to display each Borrow Book record in a table with the following columns:
        <ul>
            <li>Book ID</li>
            <li>Member who borrowed</li>
            <li>Book Name</li>
            <li>Borrow Status</li>
            <li>Date Modified</li>
        </ul>
    </li>
</ul>
<hr>
<h3>Feature 6 – Assign Fine for a User</h3>
<ul>
    <li>Library staff should be able to assign fines for a library member by providing the following details:
        <ul>
            <li>Fine ID</li>
            <li>Member ID</li>
            <li>Book ID</li>
            <li>Fine amount in LKR</li>
            <li>Date modified (system date and time).</li>
            <li>Validation: The fine amount must be within the range of 2 LKR (minimum) to 500 LKR (maximum). Amounts outside this range will not be accepted.</li>
        </ul>
    </li>
    <li>Library staff should be able to update assigned fines by Member ID, fine amount in LKR, and date modified once added to the system.</li>
    <li>Library staff should be able to delete each assigned fine detail individually.</li>
    <li>Library staff should be able to display each "Assign Fine" record in a table with the following columns:
        <ul>
            <li>Fine ID</li>
            <li>Member ID</li>
            <li>Member Name</li>
            <li>Book name related to relevant fine</li>
            <li>Fine amount in LKR</li>
            <li>Date Modified</li>
        </ul>
    </li>
</ul>

</body>
</html>
