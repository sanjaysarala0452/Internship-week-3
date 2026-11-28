# Internship-week-3

class BankAccount:
    def __init__(self, name, balance):
        self.name = name
        self.balance = balance

   def deposit(self, amount):
        self.balance += amount
        print("Amount deposited:", amount)

  def withdraw(self, amount):
      if amount <= self.balance:
            self.balance -= amount
            print("Amount withdrawn:", amount)
        else:
            print("Insufficient balance!")

   def display_balance(self):
        print("Account Holder:", self.name)
        print("Available Balance:", self.balance)


# Main program
account = BankAccount("Sanjay", 5000)

account.display_balance()
account.deposit(2000)
account.withdraw(1000)


class Library:
    def __init__(self):
        self.books = []

    def add_book(self, book):
        self.books.append(book)
        print(book, "added successfully")

    def remove_book(self, book):
        if book in self.books:
            self.books.remove(book)
            print(book, "removed successfully")
        else:
            print("Book not found")

    def issue_book(self, book):
        if book in self.books:
            self.books.remove(book)
            print(book, "issued successfully")
        else:
            print("Book not available")

    def return_book(self, book):
        self.books.append(book)
        print(book, "returned successfully")

    def display_books(self):
        print("Available Books:", self.books)


# Main program
lib = Library()

lib.add_book("Python")
lib.add_book("Java")
lib.display_books()

lib.issue_book("Python")
lib.display_books()

lib.return_book("Python")
lib.display_books()

lib.remove_book("Java")
lib.display_books()

account.display_balance()


class Calculator:

  def add(self, a, b):
        return a + b

  def subtract(self, a, b):
        return a - b

   def multiply(self, a, b):
        return a * b

  def divide(self, a, b):
        try:
            return a / b
        except ZeroDivisionError:
            return "Cannot divide by zero!"


# Main program
cal = Calculator()

try:
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))

  print("Addition:", cal.add(a, b))
    print("Subtraction:", cal.subtract(a, b))
    print("Multiplication:", cal.multiply(a, b))
    print("Division:", cal.divide(a, b))

except ValueError:
    print("Invalid input! Enter numbers only.")


mini project 

class Product:
    def __init__(self, name, price, quantity):
        self.name = name
        self.price = price
        self.quantity = quantity

    def get_total(self):
        return self.price * self.quantity


class Bill:
   def __init__(self):
        self.products = []
        self.tax_rate = 5

   def add_product(self, product):
        self.products.append(product)

  def display_bill(self):
        subtotal = 0

   print("\n========== FINAL BILL ==========")
        print(f"{'Product':<15}{'Price':<10}{'Qty':<8}{'Total'}")
        print("------------------------------------------")

   for p in self.products:
            total = p.get_total()
            subtotal += total

   print(f"{p.name:<15}{p.price:<10.2f}"
                  f"{p.quantity:<8}{total:.2f}")

   tax = subtotal * self.tax_rate / 100
        grand_total = subtotal + tax

   print("------------------------------------------")
        print("Subtotal:", subtotal)
        print("GST (5%):", tax)
        print("Grand Total:", grand_total)
        print("==========================================")


# Main program
bill = Bill()

p1 = Product("Pen", 10, 5)
p2 = Product("Book", 50, 2)
p3 = Product("Pencil", 5, 4)

bill.add_product(p1)
bill.add_product(p2)
bill.add_product(p3)

bill.display_bill()

