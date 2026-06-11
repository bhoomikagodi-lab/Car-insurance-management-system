import json
import os

POLICY_FILE = "policies.json"
CLAIM_FILE = "claims.json"


# ---------------- FILE HANDLING ----------------

def load_data(filename):
    if os.path.exists(filename):
        try:
            with open(filename, "r") as file:
                return json.load(file)
        except:
            return []
    return []


def save_data(filename, data):
    with open(filename, "w") as file:
        json.dump(data, file, indent=4)


# ---------------- PREMIUM CALCULATION ----------------

def calculate_premium(car_value):
    premium_rate = 0.05  # 5%
    return car_value * premium_rate


# ---------------- POLICY CRUD ----------------

def add_policy():
    policies = load_data(POLICY_FILE)

    policy_id = input("Enter Policy ID: ")
    owner_name = input("Enter Owner Name: ")
    car_number = input("Enter Car Number: ")
    car_model = input("Enter Car Model: ")
    car_value = float(input("Enter Car Value (₹): "))

    premium = calculate_premium(car_value)

    policy = {
        "policy_id": policy_id,
        "owner_name": owner_name,
        "car_number": car_number,
        "car_model": car_model,
        "car_value": car_value,
        "premium": premium
    }

    policies.append(policy)
    save_data(POLICY_FILE, policies)

    print("\nPolicy Added Successfully!")
    print("Calculated Premium: ₹", premium)


def view_policies():
    policies = load_data(POLICY_FILE)

    if not policies:
        print("No policies found.")
        return

    print("\n===== POLICY RECORDS =====")

    for policy in policies:
        print(f"""
Policy ID     : {policy['policy_id']}
Owner Name    : {policy['owner_name']}
Car Number    : {policy['car_number']}
Car Model     : {policy['car_model']}
Car Value     : ₹{policy['car_value']}
Premium       : ₹{policy['premium']}
----------------------------------
""")


def update_policy():
    policies = load_data(POLICY_FILE)

    policy_id = input("Enter Policy ID to Update: ")

    for policy in policies:
        if policy["policy_id"] == policy_id:

            policy["owner_name"] = input("Enter New Owner Name: ")
            policy["car_model"] = input("Enter New Car Model: ")

            new_value = float(input("Enter New Car Value: "))
            policy["car_value"] = new_value
            policy["premium"] = calculate_premium(new_value)

            save_data(POLICY_FILE, policies)

            print("Policy Updated Successfully!")
            return

    print("Policy Not Found.")


def delete_policy():
    policies = load_data(POLICY_FILE)

    policy_id = input("Enter Policy ID to Delete: ")

    updated = [p for p in policies if p["policy_id"] != policy_id]

    save_data(POLICY_FILE, updated)

    print("Policy Deleted Successfully!")


# ---------------- CLAIM MANAGEMENT ----------------

def add_claim():
    claims = load_data(CLAIM_FILE)
    policies = load_data(POLICY_FILE)

    policy_id = input("Enter Policy ID: ")

    found = False

    for policy in policies:
        if policy["policy_id"] == policy_id:
            found = True

            claim_id = input("Enter Claim ID: ")
            claim_amount = float(input("Enter Claim Amount: "))
            claim_reason = input("Enter Claim Reason: ")

            claim = {
                "claim_id": claim_id,
                "policy_id": policy_id,
                "owner_name": policy["owner_name"],
                "claim_amount": claim_amount,
                "claim_reason": claim_reason
            }

            claims.append(claim)

            save_data(CLAIM_FILE, claims)

            print("Claim Recorded Successfully!")
            break

    if not found:
        print("Policy Not Found.")


def view_claims():
    claims = load_data(CLAIM_FILE)

    if not claims:
        print("No claim records found.")
        return

    print("\n===== CLAIM RECORDS =====")

    for claim in claims:
        print(f"""
Claim ID      : {claim['claim_id']}
Policy ID     : {claim['policy_id']}
Owner Name    : {claim['owner_name']}
Claim Amount  : ₹{claim['claim_amount']}
Reason        : {claim['claim_reason']}
----------------------------------
""")


def delete_claim():
    claims = load_data(CLAIM_FILE)

    claim_id = input("Enter Claim ID to Delete: ")

    updated = [c for c in claims if c["claim_id"] != claim_id]

    save_data(CLAIM_FILE, updated)

    print("Claim Deleted Successfully!")


# ---------------- MENU ----------------

def main():
    while True:

        print("\n========== CAR INSURANCE MANAGEMENT SYSTEM ==========")
        print("1. Add Policy")
        print("2. View Policies")
        print("3. Update Policy")
        print("4. Delete Policy")
        print("5. Add Claim")
        print("6. View Claims")
        print("7. Delete Claim")
        print("8. Exit")

        choice = input("Enter Your Choice: ")

        if choice == "1":
            add_policy()

        elif choice == "2":
            view_policies()

        elif choice == "3":
            update_policy()

        elif choice == "4":
            delete_policy()

        elif choice == "5":
            add_claim()

        elif choice == "6":
            view_claims()

        elif choice == "7":
            delete_claim()

        elif choice == "8":
            print("Thank You for Using the System!")
            break

        else:
            print("Invalid Choice! Try Again.")


if __name__ == "__main__":
    main()
