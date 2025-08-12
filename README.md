**Discount Calculator**
**Overview**
This Python script provides a function to calculate discounted prices and includes a user interface to interact with the calculation. 
The program determines whether a discount should be applied based on the discount percentage and returns either the discounted price or the original price.

**Features**
calculate_discount() function that applies discounts only when they meet the minimum threshold

User-friendly input prompts for price and discount percentage

Clear output showing either the discounted price or original price with explanation

Proper handling of floating-point numbers for monetary values

Formatted currency output with 2 decimal places

**Function Documentation**
calculate_discount(price, discount_percent)
Calculates the final price after applying a discount if the discount meets the minimum threshold.

**Parameters:****

price (float): Original price of the item

discount_percent (float): Discount percentage to apply (0-100)

Returns:

float: Final price after discount if discount is 20% or higher, otherwise original price

**Behavior:**

Applies discount only if discount percentage is ≥ 20%

Returns original price unchanged for discounts < 20%

Calculates discount as: price * (1 - discount_percent/100)

**Usage**
Run the script in a Python environment

When prompted, enter:

The original price of the item (numeric value)

The discount percentage (numeric value between 0-100)

The program will display:

For discounts ≥ 20%: Original price, discount percentage, and final price

For discounts < 20%: Original price with explanation that no discount was applied