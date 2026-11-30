import csv

# Manually defined stock prices (sample values in USD)
STOCK_PRICES = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 140,
    "MSFT": 420,
    "AMZN": 175
}

def track_portfolio():
    portfolio = []
    total_investment = 0

    print("===== CODEALPHA STOCK PORTFOLIO TRACKER =====")
    print("Available stocks and sample prices:")
    for symbol, price in STOCK_PRICES.items():
        print(f"{symbol}: ${price}")

    while True:
        symbol = input("\nEnter stock symbol (or 'done' to finish): ").upper().strip()

        if symbol == "DONE":
            break

        if symbol not in STOCK_PRICES:
            print("Stock not found. Please choose a symbol from the list.")
            continue

        try:
            quantity = int(input(f"Enter quantity of {symbol}: "))
            if quantity <= 0:
                print("Quantity must be greater than zero.")
                continue
        except ValueError:
            print("Please enter a valid whole number.")
            continue

        price = STOCK_PRICES[symbol]
        value = price * quantity
        total_investment += value
        portfolio.append([symbol, quantity, price, value])
        print(f"{quantity} shares of {symbol} = ${value:.2f}")

    print("\n========== PORTFOLIO SUMMARY ==========")
    if not portfolio:
        print("No stocks were added.")
        return

    print(f"{'Stock':<10}{'Quantity':<12}{'Price':<12}{'Value':<12}")
    for symbol, quantity, price, value in portfolio:
        print(f"{symbol:<10}{quantity:<12}${price:<11.2f}${value:<11.2f}")

    print("---------------------------------------")
    print(f"Total investment value: ${total_investment:.2f}")

    save = input("\nSave portfolio to portfolio.csv? (yes/no): ").lower().strip()
    if save == "yes":
        with open("portfolio.csv", "w", newline="") as file:
            writer = csv.writer(file)
            writer.writerow(["Stock", "Quantity", "Price", "Investment Value"])
            writer.writerows(portfolio)
            writer.writerow(["", "", "Total", total_investment])
        print("Portfolio saved successfully as portfolio.csv.")

if __name__ == "__main__":
    track_portfolio()
