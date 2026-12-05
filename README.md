member = {
    "name": "Jeevan Kumar",
    "membership_id": "LIB101",
    "borrowed_books": ["Python Basics", "Data Science", "Python Basics"],
    "contact": {
        "city": "Bengaluru",
        "mobile": "9876543210"
    }
}

backup_member = member

featured_books = ("Python Basics", "Machine Learning", "Cyber Security")

returned_books = {"Data Science"}

fine_per_day = 20
days_late = 3

# print(member["contact"]["city"])
"Bengaluru"

# How many books are currently recorded in borrowed_books?
print(len(member["borrowed_books"])) 

# Which books are common between the borrowed books and the featured books?


featured_books_in_set = set(featured_books)  
print(featured_books)

borrowed_books_in_set = set(member.get("borrowed_books"))
print(borrowed_books_in_set)

print(featured_books_in_set & borrowed_books_in_set)

# print("Machine Learning" in member["borrowed_books"])
#output -> "False"

# fine = fine_per_day * days_late
#output -> 60

# print(member["name"][:6])
# output -> "Jeevan"

# print(member["membership_id"][-3:])
# output -> "1BIL"

# backup_member["contact"]["city"] = "Mysuru"
# print(member["contact"]["city"])
# output -> "Mysuru"

# print("Data Science" in returned_books and "Python Basics" in returned_books)
# output -> "False"

# backup_member["borrowed_books"].append("Machine Learning")
# print(member["borrowed_books"])
# output -> ['Python Basics', 'Data Science', 'Python Basics', 'Machine Learning']

