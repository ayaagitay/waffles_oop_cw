# Waffle Universe

A console application for ordering waffles.

## Product type

**Waffles.** 
The program works like a small waffle shop. A customer can choose a waffle, add toppings and a sauce, and then pay for the order.

## Main features

- **Three waffle types:** Classic (22,000 so'm), Belgian (25,000 so'm) and Bubble (28,000 so'm).
- **Customization:** 5 toppings (nutella, strawberries, banana, whipped cream, ice cream) and 4 sauces (maple syrup, chocolate, caramel, honey). A topping can be added more than once (it shows as x2, x3), but only one sauce is allowed per waffle.
- **Undo:** the last customization can be removed, one step at a time.
- **Several orders at the same time:** the user can start a new order, switch between unpaid orders, and cancel an order.
- **Payment by card, cash or Click.** Each method checks the details first (for example, cash must be enough to cover the total).
- **Receipt:** printed automatically after a successful payment.
- **Messages after every change:** for example, when a waffle is added or a topping is removed, the program shows the change and the new total.
- **Input checks:** the program does not crash if the user types letters or a wrong number. It asks again.

## Design patterns

### Creational pattern: Factory

"WaffleFactory" creates waffles. The menu only says which type it wants ("WaffleType.CLASSIC", "BELGIAN" or "BUBBLE"), and the factory returns the right object.

Why: the menu does not need to know about every waffle class. If we add a new waffle type later, we only change the factory and the enum, not the menu.

### Structural pattern: Decorator

Every topping or sauce is a "ToppingDecorator" that wraps a waffle. Each layer adds its own price and name, so a waffle with Nutella and honey is a plain waffle wrapped twice. "Customizer" checks the rules (only one sauce) before wrapping.

Why: there are many possible combinations of toppings. Making a separate class for each combination would be impossible. With the Decorator, we can add any number of toppings at runtime, and the price and description are always calculated correctly.

### Behavioural patterns: Strategy, Observer and Command

- **Strategy (payment):** CardPayment, CashPayment and ClickPayment all implement PaymentStrategy. The order just calls pay() and does not care which method was chosen.

Why: it is easy to add a new payment method without changing the order code.

- **Observer (notifications):** ConsoleNotifier and ReceiptPrinter watch an order. When something happens (waffle added, customized, paid), the order tells them. 
Why: the order does not have to print messages or receipts itself. We can add or remove observers without changing the order.
- **Command (undo):** every customization is saved as an AddCustomizationCommand in the order's CommandHistory. 
Why: each command remembers the waffle before the change, so undo just puts the old waffle back.

We also used the **Template Method** pattern in AbstractPayment: pay() has the same steps for every payment method, and each child class fills in its own checks.

## Git usernames and student IDs

| Git username | Student ID |
|---|---|
| Ayajan Agitaeva (ayaagitay) | 00019986 |
| ww-ny | 00019681 |

## Additional notes

- **Order of steps:** start an order first (option 1), then add a waffle (option 3). Then can the waffle be customized (option 4) or paid (option 7).
- **All prices are in so'm.**
- **Payments are only an imitation.** No real money or card data is used:
  - Card: needs the last 4 digits of the card and a 4-digit PIN. The card has a fake balance of 100,000 so'm, so a bigger order is declined.
  - Cash: the amount given must be at least the total. The change is shown.
  - Click: needs a phone number in the format +998 followed by 9 digits.
- **Undo** removes only customizations, not whole waffles. It works separately for each order, starting from the last change.
- A **cancelled** order is deleted. A **paid** order is closed and cannot be changed.
- Nothing is saved after the program closes. If the user exits with unpaid orders, the program asks for confirmation first.