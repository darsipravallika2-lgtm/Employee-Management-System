# Employee-Management-System
A simple Employee Management System developed using Python. It allows users to add, view, search, and delete employee records through a menu-driven interface.


# EMPLOYEE MANAGEMENT SYSTEM

employees = []

def add_employee():
    name = input("Enter Employee Name: ")
    emp_id = input("Enter Employee ID: ")
    salary = float(input("Enter Employee Salary: "))

    employee = {
        "Name": name,
        "ID": emp_id,
        "Salary": salary
    }

    employees.append(employee)
    print("Employee Added Successfully!")


def view_employees():
    if not employees:
        print("No Employee Records Found!")
    else:
        for emp in employees:
            print("\nEmployee Details")
            print("Name:", emp["Name"])
            print("ID:", emp["ID"])
            print("Salary:", emp["Salary"])


def search_employee():
    emp_id = input("Enter Employee ID: ")

    for emp in employees:
        if emp["ID"] == emp_id:
            print("Employee Found!")
            print(emp)
            return

    print("Employee Not Found!")


def delete_employee():
    emp_id = input("Enter Employee ID: ")

    for emp in employees:
        if emp["ID"] == emp_id:
            employees.remove(emp)
            print("Employee Deleted Successfully!")
            return

    print("Employee Not Found!")


while True:
    print("\n===== EMPLOYEE MANAGEMENT SYSTEM =====")
    print("1. Add Employee")
    print("2. View Employees")
    print("3. Search Employee")
    print("4. Delete Employee")
    print("5. Exit")

    choice = input("Enter Your Choice: ")

    if choice == "1":
        add_employee()
    elif choice == "2":
        view_employees()
    elif choice == "3":
        search_employee()
    elif choice == "4":
        delete_employee()
    elif choice == "5":
        print("Thank You!")
        break
    else:
        print("Invalid Choice!")

