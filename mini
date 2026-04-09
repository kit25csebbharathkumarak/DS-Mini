def bubble_sort(prices):
    n = len(prices)
    for i in range(n):
        swapped = False
        for j in range(0, n - i - 1):
            if prices[j] > prices[j + 1]:
                prices[j], prices[j + 1] = prices[j + 1], prices[j]
                swapped = True
        if not swapped:
            break
    return prices

def main():
    print("Welcome to the Small Shop Product Price Sorter!")
    print("This program sorts product prices in ascending order using bubble sort.\n")

    while True:
        try:
            num_prices = int(input("Enter the number of product prices you want to sort: "))
            if num_prices <= 0:
                print("Number of prices must be positive. Please try again.")
                continue
            break
        except ValueError:
            print("Invalid input. Please enter a positive integer.")

    product_prices = []
    for i in range(num_prices):
        while True:
            try:
                price = float(input(f"Enter price for product {i+1}: "))
                product_prices.append(price)
                break
            except ValueError:
                print("Invalid input. Please enter a numeric value for the price.")

    print("\nOriginal product prices:")
    print(product_prices)

    sorted_prices = bubble_sort(product_prices)

    print("\nSorted product prices (ascending order):")
    print(sorted_prices)

if __name__ == "__main__":
    main()
