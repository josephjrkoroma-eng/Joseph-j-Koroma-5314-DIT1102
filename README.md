[test.py](https://github.com/user-attachments/files/24077002/test.py)# Joseph-j-Koroma-5314-DIT1102
#operation
[operation.py](https://github.com/user-attachments/files/24076867/operation.py)
genres = ("Fiction", "Non-Fiction", "Sci-Fi", "Mystery", "Romance")
books = {}
members = []


#CRUD FUNCTIONS

def add_book(isbn, title, author, genre, total_copies):
    if isbn in books:
        return "Book already exists."
    if genre not in genres:
        return "Invalid genre."
    books[isbn] = {
        "title": title,
        "author": author,
        "genre": genre,
        "total_copies": total_copies,
        "available_copies": total_copies
    }
    return "Book added successfully."


def add_member(member_id, name, email):
    for m in members:
        if m["member_id"] == member_id:
            return "Member already exists."
    members.append({
        "member_id": member_id,
        "name": name,
        "email": email,
        "borrowed_books": []
    })
    return "Member added successfully."


def search_books(keyword):
    results = []
    for isbn, details in books.items():
        if keyword.lower() in details["title"].lower() or keyword.lower() in details["author"].lower():
            results.append((isbn, details))
    return results


def update_book(isbn, title=None, author=None, genre=None, total_copies=None):
    if isbn not in books:
        return "Book not found."
    if genre and genre not in genres:
        return "Invalid genre."
    if title: books[isbn]["title"] = title
    if author: books[isbn]["author"] = author
    if genre: books[isbn]["genre"] = genre
    if total_copies:
        diff = total_copies - books[isbn]["total_copies"]
        books[isbn]["total_copies"] = total_copies
        books[isbn]["available_copies"] += diff
    return "Book updated successfully."


def delete_book(isbn):
    if isbn not in books:
        return "Book not found."
    for m in members:
        if isbn in m["borrowed_books"]:
            return "Cannot delete — book currently borrowed."
    del books[isbn]
    return "Book deleted successfully."


def update_member(member_id, name=None, email=None):
    for m in members:
        if m["member_id"] == member_id:
            if name: m["name"] = name
            if email: m["email"] = email
            return "Member updated successfully."
    return "Member not found."


def delete_member(member_id):
    for m in members:
        if m["member_id"] == member_id:
            if m["borrowed_books"]:
                return "Cannot delete — member has borrowed books."
            members.remove(m)
            return "Member deleted successfully."
    return "Member not found."


#BORROW/RETURN FUNCTIONS

def borrow_book(member_id, isbn):
    if isbn not in books:
        return "Book not found."
    for m in members:
        if m["member_id"] == member_id:
            if len(m["borrowed_books"]) >= 3:
                return "Limit reached (3 books)."
            if books[isbn]["available_copies"] == 0:
                return "No copies available."
            m["borrowed_books"].append(isbn)
            books[isbn]["available_copies"] -= 1
            return "Book borrowed successfully."
    return "Member not found."
[demo.py](https://github.com/user-attachments/files/24076892/demo.py)# demo.py
from operation import*

print("Mini Library Management System")

print(add_book("001", "Python Basics", "John Doe", "Non-Fiction", 5))
print(add_book("002", "Space Odyssey", "Arthur Clarke", "Sci-Fi", 3))
print(add_member("M001", "joseph", "alice@mail.com"))
print(add_member("M002", "Bob", "bob@mail.com"))

print(borrow_book("M001", "001"))
print(borrow_book("M001", "002"))
print(return_book("M001", "001"))

print(search_books("Python"))
print(delete_book("001"))
print(delete_member("M002"))


def return_book(member_id, isbn):
    for m in members:
        if m["member_id"] == member_id:
            if isbn not in m["borrowed_books"]:
                return "Book not borrowed by this member."
            m["borrowed_books"].remove(isbn)
            books[isbn]["available_copies"] += 1
            return "Book returned successfully."
    return "Member not found."

    #demo[demo.py](https://github.com/user-attachments/files/24076904/demo.py)
# demo.py
from operation import*

print("Mini Library Management System")

print(add_book("001", "Python Basics", "John Doe", "Non-Fiction", 5))
print(add_book("002", "Space Odyssey", "Arthur Clarke", "Sci-Fi", 3))
print(add_member("M001", "joseph", "alice@mail.com"))
print(add_member("M002", "Bob", "bob@mail.com"))

print(borrow_book("M001", "001"))
print(borrow_book("M001", "002"))
print(return_book("M001", "001"))

print(search_books("Python"))
print(delete_book("001"))
print(delete_member("M002"))

#test


[U# tests.py
from operation import *

# Reset data for testing
books.clear()
members.clear()

assert add_book("B1", "AI for All", "Smith", "Non-Fiction", 2) == "Book added successfully."
assert add_member("M1", "Eve", "eve@mail.com") == "Member added successfully."
assert borrow_book("M1", "B1") == "Book borrowed successfully."
assert borrow_book("M1", "B1") == "Book borrowed successfully."
assert borrow_book("M1", "B1") == "No copies available."
assert return_book("M1", "B1") == "Book returned successfully."
assert delete_book("B1") == "Cannot delete — book currently borrowed." or "Book deleted successfully."

print("All tests passed!")ploading test.py…]()

#ranshion

[oop ransh.docx](https://github.com/user-attachments/files/24077198/oop.ransh.docx)




