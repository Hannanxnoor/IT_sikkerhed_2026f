# IT_sikkerhed_2026f tjek 5feb.py filen for bedre opstilles af opgaverne :D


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

## Security Gates – Placering af testopgaver (lavede et pænere tabel på word men den kan kun opstilles sådan her :c) 

| Opgave | Security gate | Hvorfor |
|------|---------------|--------|
| Ækvivalensklasser | Code / Dev gate | Anvendes til at sikre korrekt input validering ved at opdele data i gyldige og ugyldige klasser allerede på kode niveau. |
| Grænseværditest | Code / Dev gate | Bruges til at verificere, at systemet håndterer input korrekt ved de tilladte grænser og undgår fejl ved kanttilfælde. |
| CRUD(L) | Integration gate | Tester oprettelse, ændring og sletning af brugere og sikrer korrekt autorisation og adgang mellem systemdele. |
| Cycle process test | System gate | Tester at login processen fungerer korrekt og stabilt gennem gentagne forløb og fejlsituationer. |
| Test pyramiden | Code / Dev gate | Her er fokus på unit , integration og systemtests og sikrer kvalitet før integration og release. |
| Decision table test | System gate | Validerer kompleks adgangslogik ved at teste alle relevante kombinationer af betingelser og handlinger. |







