# HorizonTechX_STOCKPORTFOLIO
# ============================================
#        STOCK PORTFOLIO TRACKER
# ============================================

# Hardcoded stock prices
stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 135,
    "MSFT": 320,
    "AMZN": 145
}


def main():

    print("=" * 50)
    print("        STOCK PORTFOLIO TRACKER")
    print("=" * 50)

    print("\nAvailable Stocks")

    for stock, price in stock_prices.items():
        print(f"{stock} : ${price}")

    print("\nEnter 'done' when you finish.\n")

    portfolio = {}
    total_value = 0

    while True:

        stock_name = input("Enter Stock Symbol: ").upper()

        if stock_name == "DONE":
            break

        if stock_name not in stock_prices:
            print("Stock not available. Please try again.\n")
            continue

        quantity = int(input("Enter Quantity: "))

        portfolio[stock_name] = portfolio.get(stock_name, 0) + quantity

        investment = stock_prices[stock_name] * quantity

        total_value += investment

        print(f"Added {quantity} shares of {stock_name}")
        print()

    print("\n" + "=" * 50)
    print("PORTFOLIO SUMMARY")
    print("=" * 50)

    with open("portfolio_summary.txt", "w") as file:

        file.write("STOCK PORTFOLIO SUMMARY\n")
        file.write("=" * 35 + "\n\n")

        for stock, quantity in portfolio.items():

            price = stock_prices[stock]
            value = price * quantity

            print(f"{stock}")
            print(f"Quantity : {quantity}")
            print(f"Price    : ${price}")
            print(f"Value    : ${value}")
            print("-" * 35)

            file.write(f"{stock}\n")
            file.write(f"Quantity : {quantity}\n")
            file.write(f"Price    : ${price}\n")
            file.write(f"Value    : ${value}\n")
            file.write("-" * 35 + "\n")

        print(f"\nTotal Investment Value = ${total_value}")

        file.write(f"\nTotal Investment Value = ${total_value}")

    print("\nPortfolio saved successfully as 'portfolio_summary.txt'.")


if __name__ == "__main__":
    main()
