# IT_sikkerhed_2026f


# IT-sikkerhed emne: Login & adgangskontrol
# Eksempler på teststrategier i et samlet dokument

print("\n=== 1. Ækvivalensklasser (password længde) ===")

def validate_password(password):
    return 8 <= len(password) <= 12

print(validate_password("123"))        # For kort
print(validate_password("12345678"))   # Gyldig/Perfekt
print(validate_password("1234567891011123"))  # For lang


print("\n=== 2. Grænseværditest (maks 12 tegn) ===")

MAX_LENGTH = 12

def validate_input(text):
    return len(text) <= MAX_LENGTH

print(validate_input("a" * 11))  # Lige under
print(validate_input("a" * 12))  # På grænsen
print(validate_input("a" * 13))  # Lige over


print("\n=== 3. CRUD(L) Brugerhåndtering ===")

users = []

# Create
users.append("admin")
# Read
print(users)
# Update
users[0] = "superadmin"
# Delete
users.remove("superadmin")
# (L) List
print(users)


print("\n=== 4. Cycle process test (login-flow) ===")

def login_cycle(username, password):
    if username != "admin":
        return "User not found"
    if password != "1234":
        return "Wrong password"
    return "Login successful"

print(login_cycle("admin", "1234"))   # Ideelt forløb
print(login_cycle("admin", "0000"))   # Forkert password
print(login_cycle("guest", "1234"))   # Forkert bruger


print("\n=== 5. Test pyramiden ===")

# Unit test
def is_admin(role):
    return role == "admin"

# Integration test
def access_system(role):
    if is_admin(role):
        return "Access granted"
    return "Access denied"

# System test
print(access_system("admin"))
print(access_system("user"))


print("\n=== 6. Decision table test ===")

def can_access(is_logged_in, is_admin):
    if is_logged_in and is_admin:
        return "Access granted"
    return "Access denied"

print(can_access(True, True))
print(can_access(True, False))
print(can_access(False, True))
print(can_access(False, False))
