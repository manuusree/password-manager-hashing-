# password-manager-hashing-
import hashlib
import json
import os

FILE_NAME = "passwords.json"

def hash_password(password):
    return hashlib.sha256(password.encode()).hexdigest()

def load_passwords():
    if os.path.exists(FILE_NAME):
        with open(FILE_NAME, "r") as f:
            return json.load(f)
    return {}

def save_passwords(data):
    with open(FILE_NAME, "w") as f:
        json.dump(data, f, indent=4)

def add_password(site, password):
    data = load_passwords()
    data[site] = hash_password(password)
    save_passwords(data)
    print("Password saved securely.")

def view_password(site):
    data = load_passwords()
    print(data.get(site, "Not found"))

if __name__ == "__main__":
    while True:
        print("\n1. Add Password\n2. View Password\n3. Exit")
        choice = input("Choose: ")

        if choice == "1":
            add_password(input("Site: "), input("Password: "))
        elif choice == "2":
            view_password(input("Site: "))
        elif choice == "3":
            break
