stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 420,
    "AMZN": 190
}

portfolio = {}
total_investment = 0

print("\n===== STOCK PORTFOLIO TRACKER =====")

while True:
    stock = input("\nEnter Stock Symbol (AAPL, TSLA, GOOGL, MSFT, AMZN): ").upper()

    if stock not in stock_prices:
        print("Invalid stock symbol! Try again.")
        continue

    try:
        quantity = int(input("Enter Quantity: "))

        if quantity <= 0:
            print("Quantity must be greater than 0.")
            continue

    except ValueError:
        print("Please enter a valid number.")
        continue

    investment = stock_prices[stock] * quantity

    portfolio[stock] = {
        "Quantity": quantity,
        "Price": stock_prices[stock],
        "Investment": investment
    }

    total_investment += investment

    choice = input("Add another stock? (yes/no): ").lower()

    if choice != "yes":
        break

print("\n========== PORTFOLIO SUMMARY ==========")

for stock, details in portfolio.items():
    print(f"\nStock: {stock}")
    print(f"Price per Share: ${details['Price']}")
    print(f"Quantity: {details['Quantity']}")
    print(f"Investment Value: ${details['Investment']}")

print("\n--------------------------------------")
print(f"Total Portfolio Value: ${total_investment}")
print("--------------------------------------")

save = input("\nDo you want to save the report? (yes/no): ").lower()

if save == "yes":
    with open("portfolio_report.txt", "w") as file:
        file.write("STOCK PORTFOLIO REPORT\n")
        file.write("======================\n\n")

        for stock, details in portfolio.items():
            file.write(f"Stock: {stock}\n")
            file.write(f"Price: ${details['Price']}\n")
            file.write(f"Quantity: {details['Quantity']}\n")
            file.write(f"Investment: ${details['Investment']}\n\n")

        file.write(f"Total Portfolio Value: ${total_investment}")

    print("Report saved successfully as portfolio_report.txt")

print("\nThank You for Using Stock Portfolio Tracker!")# CodeAlpha_stock_portfolio_tracker
