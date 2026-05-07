## Search & Filter Features🔍

Two new features were added to the system:

### 1. Borrowed Books Filter📚

The `borrowedBooks` button displays only books that are not returned yet.

A new method called:

```java
findBorrowedBooks()

was added inside `BorrowDAO.java`.


### 2. Search by IDs🧾

The `search by ids` button searches borrow records using:

- `book_id`
- `student_id`


A new method called:

```java
searchByBookIdAndStudentId()
```

was added inside `BorrowDAO.java`.

The controller reads selected IDs from the combo boxes and refreshes the table with matching results.
