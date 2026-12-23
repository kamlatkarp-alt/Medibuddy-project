"""MediBuddy-style Healthcare Management System (student project)."""
import hashlib
import json
import os
from datetime import datetime

DATA_FILE = "medibuddy_data.json"

DOCTORS = {
    "1": ("Dr. Asha Mehta", "General Physician", 400),
    "2": ("Dr. Ravi Shah", "Cardiologist", 800),
    "3": ("Dr. Neha Patel", "Dermatologist", 600),
    "4": ("Dr. Imran Khan", "Paediatrician", 500),
}
SLOTS = ["10:00", "11:00", "12:00", "17:00", "18:00"]
MEDICINES = {
    "1": ("ORS sachet", 25),
    "2": ("Antiseptic liquid", 90),
    "3": ("Bandage roll", 40),
    "4": ("Digital thermometer", 220),
}
LAB_TESTS = {
    "1": ("Complete Blood Count", 350),
    "2": ("Blood Sugar (Fasting)", 120),
    "3": ("Lipid Profile", 600),
    "4": ("Thyroid Profile", 500),
}


def load_data():
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE) as f:
            return json.load(f)
    return {"users": {}}


def save_data(data):
    with open(DATA_FILE, "w") as f:
        json.dump(data, f, indent=2)


def hash_password(password):
    # Simple hashing for a demo; real apps need salted, slow hashing
    return hashlib.sha256(password.encode()).hexdigest()


def register(data):
    username = input("Choose a username: ").strip().lower()
    if not username or username in data["users"]:
        print("Username is empty or already taken.")
        return
    password = input("Choose a password (min 4 characters): ")
    if len(password) < 4:
        print("Password is too short.")
        return
    data["users"][username] = {
        "password": hash_password(password),
        "appointments": [],
        "orders": [],
    }
    save_data(data)
    print("Registration successful. You can log in now.")


def login(data):
    username = input("Username: ").strip().lower()
    password = input("Password: ")
    user = data["users"].get(username)
    if user and user["password"] == hash_password(password):
        print(f"\nWelcome, {username}!")
        return username
    print("Invalid username or password.")
    return None


def book_appointment(data, username):
    print("\n--- Doctors ---")
    for key, (name, speciality, fee) in DOCTORS.items():
        print(f"{key}. {name} | {speciality} | Rs.{fee}")
    choice = input("Select doctor: ")
    if choice not in DOCTORS:
        print("Invalid choice.")
        return

    try:
        date = datetime.strptime(input("Date (DD-MM-YYYY): "), "%d-%m-%Y").date()
    except ValueError:
        print("Invalid date format.")
        return
    if date < datetime.now().date():
        print("You cannot book a past date.")
        return

    name, speciality, fee = DOCTORS[choice]
    date_text = date.strftime("%d-%m-%Y")
    booked = {
        a["time"]
        for u in data["users"].values()
        for a in u["appointments"]
        if a["doctor"] == name and a["date"] == date_text
    }
    free = [s for s in SLOTS if s not in booked]
    if date == datetime.now().date():
        free = [s for s in free if s > datetime.now().strftime("%H:%M")]
    if not free:
        print("No slots available on this date.")
        return

    print("Available slots:", ", ".join(free))
    time = input("Enter time: ").strip()
    if time not in free:
        print("Slot not available.")
        return

    data["users"][username]["appointments"].append(
        {"doctor": name, "date": date_text, "time": time, "fee": fee}
    )
    save_data(data)
    print(f"Appointment booked with {name} on {date_text} at {time}.")


def show_appointments(data, username):
    appointments = data["users"][username]["appointments"]
    if not appointments:
        print("No appointments.")
    for i, a in enumerate(appointments, 1):
        print(f"{i}. {a['doctor']} | {a['date']} {a['time']} | Rs.{a['fee']}")
    return appointments


def cancel_appointment(data, username):
    appointments = show_appointments(data, username)
    if not appointments:
        return
    choice = input("Number to cancel: ")
    if choice.isdigit() and 1 <= int(choice) <= len(appointments):
        appointments.pop(int(choice) - 1)
        save_data(data)
        print("Appointment cancelled.")
    else:
        print("Invalid choice.")


def place_order(data, username, catalogue, kind):
    cart = []
    while True:
        print(f"\n--- {kind} ---")
        for key, (name, price) in catalogue.items():
            print(f"{key}. {name} - Rs.{price}")
        choice = input("Select item (0 to finish): ")
        if choice == "0":
            break
        if choice not in catalogue:
            print("Invalid choice.")
            continue
        quantity = input("Quantity: ")
        if not quantity.isdigit() or int(quantity) < 1:
            print("Enter a positive number.")
            continue
        name, price = catalogue[choice]
        cart.append({"item": name, "qty": int(quantity), "amount": price * int(quantity)})

    if not cart:
        print("Nothing ordered.")
        return
    total = sum(c["amount"] for c in cart)
    print("\n===== BILL =====")
    for c in cart:
        print(f"{c['item']} x {c['qty']} = Rs.{c['amount']}")
    print(f"Total: Rs.{total}")
    if input("Confirm order? (y/n): ").lower() == "y":
        data["users"][username]["orders"].append(
            {"type": kind, "items": cart, "total": total}
        )
        save_data(data)
        print("Order placed successfully.")


def show_orders(data, username):
    orders = data["users"][username]["orders"]
    if not orders:
        print("No orders yet.")
    for i, order in enumerate(orders, 1):
        items = ", ".join(f"{c['item']} x {c['qty']}" for c in order["items"])
        print(f"{i}. {order['type']}: {items} | Rs.{order['total']}")


def user_menu(data, username):
    while True:
        print("\n1. Book appointment\n2. View appointments\n3. Cancel appointment"
              "\n4. Order medicines\n5. Book lab test\n6. Order history\n7. Logout")
        choice = input("Choice: ")
        if choice == "1":
            book_appointment(data, username)
        elif choice == "2":
            show_appointments(data, username)
        elif choice == "3":
            cancel_appointment(data, username)
        elif choice == "4":
            place_order(data, username, MEDICINES, "Medicines")
        elif choice == "5":
            place_order(data, username, LAB_TESTS, "Lab Tests")
        elif choice == "6":
            show_orders(data, username)
        elif choice == "7":
            break
        else:
            print("Invalid choice.")


def main():
    data = load_data()
    while True:
        print("\n===== MEDIBUDDY HEALTHCARE =====\n1. Register\n2. Login\n3. Exit")
        choice = input("Choice: ")
        if choice == "1":
            register(data)
        elif choice == "2":
            username = login(data)
            if username:
                user_menu(data, username)
        elif choice == "3":
            print("Thank you. Stay healthy!")
            break
        else:
            print("Invalid choice.")


if __name__ == "__main__":
    main()
