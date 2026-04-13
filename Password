import itertools
 
# Provided information
name = "Ali Mustafa"
birthyear = "1990"
favorite_footballer = "messi"
cat_name = "siri"
son_name = "ahmed"
occupation = "programmer"
personal_traits = ["normal"]
 
# Creating a list of all possible components
components = [
    name.replace(" ", "").lower(),
    birthyear,
    favorite_footballer,
    cat_name,
    son_name,
    occupation,
] + personal_traits
 
# Generate possible passwords using combinations
possible_passwords = set()
 
# Create combinations of different lengths
for r in range(2, len(components) + 1):
    for combo in itertools.permutations(components, r):
        password = ''.join(combo)
        possible_passwords.add(password)
 
# Print all possible passwords to the console
print(f"Total possible passwords found: {len(possible_passwords)}\n")
print("=" * 50)
 
for i, password in enumerate(sorted(possible_passwords), start=1):
    print(f"{i}. {password}")
