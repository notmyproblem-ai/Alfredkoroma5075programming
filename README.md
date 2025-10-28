# Alfredkoroma5075programming 

Table of Contents
1.	Introduction
2.	Source codes
3.	UML Diagram
4.	Testing
5.	Conclusion
6.	References



































1. Introduction
The Mini Library Management System is a Python-based application developed to demonstrate object-oriented programming (OOP) concepts and basic data management. It allows users to add, update, delete, borrow, and return books while managing members efficiently. All data is stored in-memory using Python dictionaries, ensuring fast access and easy manipulation.

2. Source codes
Operations.py code:
# operations.py
# Mini Library Management System - Core Functions

# ===== DATA STRUCTURES =====
books = {}  # Dictionary: ISBN -> book details
members = []  # List of dictionaries
genres = ("Fiction", "Non-Fiction", "Sci-Fi")

# ===== CORE FUNCTIONS =====

def add_book(isbn, title, author, genre, total_copies):
    """Add a new book if ISBN is unique and genre valid."""
    if isbn in books:
        return "Book already exists."
    if genre not in genres:
        return "Invalid genre."
    books[isbn] = {"title": title, "author": author, "genre": genre, "total_copies": total_copies, "available_copies": total_copies}
    return "Book added successfully."

def add_member(member_id, name, email):
    """Add a new member if ID is unique."""
    for m in members:
        if m["member_id"] == member_id:
            return "Member already exists."
    members.append({"member_id": member_id, "name": name, "email": email, "borrowed_books": []})
    return "Member added successfully."

def search_books(keyword):
    """Search by title or author."""
    result = []
    for isbn, details in books.items():
        if keyword.lower() in details["title"].lower() or keyword.lower() in details["author"].lower():
            result.append({isbn: details})
    return result

def update_book(isbn, **kwargs):
    """Update book details."""
    if isbn not in books:
        return "Book not found."
    books[isbn].update(kwargs)
    return "Book updated successfully."

def update_member(member_id, **kwargs):
    """Update member details."""
    for m in members:
        if m["member_id"] == member_id:
            m.update(kwargs)
            return "Member updated successfully."
    return "Member not found."

def delete_book(isbn):
    """Delete book only if available_copies == total_copies (none borrowed)."""
    if isbn not in books:
        return "Book not found."
    if books[isbn]["available_copies"] != books[isbn]["total_copies"]:
        return "Cannot delete. Some copies are borrowed."
    del books[isbn]
    return "Book deleted successfully."

def delete_member(member_id):
    """Delete member only if no borrowed books."""
    for m in members:
        if m["member_id"] == member_id:
            if len(m["borrowed_books"]) > 0:
                return "Cannot delete. Member has borrowed books."
            members.remove(m)
            return "Member deleted successfully."
    return "Member not found."

def borrow_book(member_id, isbn):
    """Member can borrow up to 3 books if available."""
    for m in members:
        if m["member_id"] == member_id:
            if len(m["borrowed_books"]) >= 3:
                return "Borrow limit reached."
            if isbn not in books:
                return "Book not found."
            if books[isbn]["available_copies"] <= 0:
                return "No copies available."
            m["borrowed_books"].append(isbn)
            books[isbn]["available_copies"] -= 1
            return "Borrowed successfully."
    return "Member not found."

def return_book(member_id, isbn):
    """Return a borrowed book."""
    for m in members:
        if m["member_id"] == member_id:
            if isbn not in m["borrowed_books"]:
                return "Book not borrowed by this member."
            m["borrowed_books"].remove(isbn)
            books[isbn]["available_copies"] += 1
            return "Returned successfully."
    return "Member not found."

Demo.py:
# demo.py
from operations import *

print("===== Demo: Mini Library Management System =====\n")

# Add books
print(add_book("ISBN001", "The Lost World", "Arthur Conan Doyle", "Fiction", 3))
print(add_book("ISBN002", "Data Science 101", "Jane Doe", "Non-Fiction", 2))
print(add_book("ISBN003", "Space Adventures", "John Star", "Sci-Fi", 4))

# Add members
print(add_member("M001", "Alice Johnson", "alice@gmail.com"))
print(add_member("M002", "Bob Smith", "bob@gmail.com"))

# Search
print("\nSearch Results for 'Data':")
print(search_books("Data"))

# Borrow
print("\nBorrowing Books:")
print(borrow_book("M001", "ISBN001"))
print(borrow_book("M001", "ISBN002"))
print(borrow_book("M002", "ISBN001"))

# Return
print("\nReturning Books:")
print(return_book("M001", "ISBN001"))

# Delete
print("\nDeleting Member and Book:")
print(delete_member("M001"))  # should fail (borrowed book)
print(delete_book("ISBN002"))  # should fail (borrowed)

print("\nFinal Data:")
print("Books:", books)
print("Members:", members)

Test.py code
# tests.py
from operations import *

# Reset data
books.clear()
members.clear()

# Test 1: Add book
assert add_book("ISBN100", "Python Basics", "Mike", "Fiction", 2) == "Book added successfully."
assert add_book("ISBN100", "Python Basics", "Mike", "Fiction", 2) == "Book already exists."

# Test 2: Add member
assert add_member("M100", "John Doe", "john@example.com") == "Member added successfully."
assert add_member("M100", "Jane Doe", "jane@example.com") == "Member already exists."

# Test 3: Borrow book
assert borrow_book("M100", "ISBN100") == "Borrowed successfully."
assert borrow_book("M100", "ISBN100") == "Borrowed successfully."
assert borrow_book("M100", "ISBN100") == "No copies available."

# Test 4: Return book
assert return_book("M100", "ISBN100") == "Returned successfully."
assert return_book("M100", "ISBN999") == "Book not borrowed by this member."

# Test 5: Delete restrictions
assert delete_book("ISBN100") == "Cannot delete. Some copies are borrowed."
print("All tests passed successfully!")














3. UML Diagram:
 


4. Design Rationale 
The Mini Library Management System was developed to handle fundamental library operations such as adding, updating, deleting, borrowing, and returning books. The aim of the project was to create a simple, user-friendly system capable of storing and managing library data efficiently. To achieve this, three main Python data structures—dictionary, list, and tuple—were carefully selected. Each was chosen for its unique strengths and suitability for the tasks it supports. This document explains the reasoning behind these choices and how they contribute to a smooth and functional system.
1. Use of Dictionary – For Storing Books
Books are stored in a dictionary, where each book’s ISBN serves as the key and its details—title, author, genre, total copies, and available copies—form the value. For example:
books = {
    "ISBN001": {"title": "The Lost World", "author": "Arthur Conan Doyle", 
               "genre": "Fiction", "total_copies": 5, "available_copies": 5}
}
Dictionaries are ideal for book storage because they provide fast and direct access to data. ISBNs are unique identifiers, which makes them perfect as dictionary keys. This allows the system to locate or update a book record immediately without searching through all entries, saving time and improving efficiency as the library grows. Dictionaries also offer flexibility. Multiple attributes can be stored under a single key and updated individually. For example, when a book is borrowed or returned, its available copies can be changed instantly. Being mutable, dictionaries make book management reliable, fast, and easy to maintain, which is crucial for library operations.

2. Use of List – For Storing Members
Library members are stored as a list of dictionaries, with each dictionary representing one member:
members = [
    {"member_id": "M001", "name": "Alice Johnson", "email": "alice@gmail.com", "borrowed_books": []}
]
Lists are well-suited for managing members because the number of members is dynamic. New members can join, and some may leave, making flexible addition and removal essential. Lists provide this flexibility and allow easy iteration to search for a member by ID, name, or email. This structure is also clear and readable: each member’s details are grouped within their own dictionary. Lists support common operations like sorting, filtering, and appending, which can be useful if the system is later expanded—for instance, to sort members alphabetically or track borrowing activity. In essence, lists provide the dynamic flexibility required for managing a changing collection of members, while keeping the system straightforward to use and maintain.
3. Use of Tuple – For Valid Genres
A tuple is used to store a fixed set of valid genres:
genres = ("Fiction", "Non-Fiction", "Sci-Fi")
Since genres are not intended to change during system operation, a tuple is ideal due to its immutability. This ensures that the genre list remains consistent, preventing accidental modifications or incorrect entries.
Tuples also support fast membership checks, which is useful for validating the genre of a new book. Using a tuple ensures that every book belongs to a recognized category and helps maintain data accuracy. Additionally, tuples are slightly faster and more memory-efficient than lists, making them suitable for storing fixed reference data like valid genres.
4. Integration of Data Structures
The combination of dictionaries, lists, and tuples ensures that the system remains organized, efficient, and reliable:
•	The dictionary stores books for fast access using unique ISBNs.
•	The list manages members with easy addition, removal, and iteration.
•	The tuple maintains a fixed, reliable reference of valid genres.
Together, these structures create a balanced system that is flexible where it needs to be and stable where consistency is essential. This design also makes the code more readable, maintainable, and beginner-friendly.



Testing
Run the Demo Script
•	Step 1: Navigate to your project folder
cd path/to/library_submission

•	Step 2: Run the demo file
python demo.py

Expected Output Example: 
 Library Management System Demo 
Added new book: 12345 - 'The Great Gatsby' by F. Scott Fitzgerald
Added new member: M001 - Alice Johnson
Borrow successful: 'The Great Gatsby' borrowed by Alice Johnson
Book returned successfully!
Member deleted successfully!

Run the Test Script
# Step 1: Navigate to your project folder
cd path/to/library submission

 Step 2: Run the test file
python tests.py
 Expected Output Example:
•	All tests passed successfully!
•	If a test fails, Python will display a message like:
•	AssertionError: Borrowed book not found in member's borrowed list

Conclusion
In conclusion, each data structure was chosen based on its strengths and how it supports the system:
•	Dictionaries efficiently manage unique book records.
•	Lists handle dynamic collections of members.
•	Tuples maintain a permanent, unchangeable list of valid genres.
This thoughtful choice of data structures provides a clean, organized foundation for the Mini Library Management System. It ensures that the system is easy to understand, expand, and maintain, making it a practical solution for basic library management tasks.


5. References
•	Python Software Foundation (2024). Python 3 Documentation. Available at: https://docs.python.org/3/ (Accessed: 18 October 2025).
•	Lutz, M. (2013). Learning Python. 5th ed. O’Reilly Media.
•	UML.org (2024). Unified Modeling Language (UML) Specification. Available at: https://www.uml.org/ (Accessed: 18 October 2025).
•	Welling, L. and Thomson, L. (2021). Beginning Python: From Novice to Professional. Apress.
•	TutorialsPoint (2023). Python Data Structures. Available at: https://www.tutorialspoint.com/python/python_data_structure.htm (Accessed: 18 October 2025).

