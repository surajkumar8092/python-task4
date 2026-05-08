import csv

FILE_NAME = "C:/Users/New/Downloads/expense_data_1.csv"

# ---------------- ADD EXPENSE ---------------- #

def add_expense():

    date = input("Enter Date: ")
    account = input("Enter Account: ")
    category = input("Enter Category: ")
    subcategory = input("Enter Subcategory: ")
    note = input("Enter Note: ")
    amount = input("Enter Amount: ")

    new_row = {
        "Date": date,
        "Account": account,
        "Category": category,
        "Subcategory": subcategory,
        "Note": note,
        "INR": amount,
        "Income/Expense": "Expense",
        "Note.1": "",
        "Amount": amount,
        "Currency": "INR",
        "Account.1": amount
    }

    with open(FILE_NAME, "a", newline="", encoding="utf-8") as file:
        writer = csv.DictWriter(file, fieldnames=new_row.keys())

        writer.writerow(new_row)

    print("Expense Added Successfully!")


# ---------------- VIEW ALL EXPENSES ---------------- #

def view_expenses():

    with open(FILE_NAME, "r", encoding="utf-8") as file:

        reader = csv.DictReader(file)

        print("\n===== ALL EXPENSES =====\n")

        for row in reader:

            print(
                f"Date: {row['Date']} | "
                f"Category: {row['Category']} | "
                f"Amount: ₹{row['Amount']} | "
                f"Note: {row['Note']}"
            )


# ---------------- SEARCH BY CATEGORY ---------------- #

def search_category():

    search = input("Enter Category: ").lower()

    found = False

    with open(FILE_NAME, "r", encoding="utf-8") as file:

        reader = csv.DictReader(file)

        print("\n===== SEARCH RESULTS =====\n")

        for row in reader:

            if row["Category"].lower() == search:

                found = True

                print(
                    f"Date: {row['Date']} | "
                    f"Amount: ₹{row['Amount']} | "
                    f"Note: {row['Note']}"
                )

    if not found:
        print("No matching category found.")


# ---------------- MONTHLY TOTAL ---------------- #

def monthly_total():

    month = input("Enter month (MM/YYYY): ")

    total = 0

    with open(FILE_NAME, "r", encoding="utf-8") as file:

        reader = csv.DictReader(file)

        for row in reader:

            if month in row["Date"]:

                try:
                    total += float(row["Amount"])
                except:
                    pass

    print(f"\nTotal Spending for {month}: ₹{total}")


# ---------------- MENU ---------------- #
def menu():

    while True:

        print("\n===== EXPENSE TRACKER =====")
        print("1. Add Expense")
        print("2. View Expenses")
        print("3. Search by Category")
        print("4. Monthly Total")
        print("5. Exit")

        choice = input("Enter Choice: ")

        if choice == "1":
            add_expense()

        elif choice == "2":
            view_expenses()

        elif choice == "3":
            search_category()

        elif choice == "4":
            monthly_total()

        elif choice == "5":
            print("Goodbye!")
            break

        else:
            print("Invalid Choice")


menu()