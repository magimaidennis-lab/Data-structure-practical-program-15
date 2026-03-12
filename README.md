# Data-structure-practical-program-15
cart = []

def add_item(item, price, qty):
    cart.append([item, price, qty])

def remove_item(item):
    for i in cart:
        if i[0] == item:
            cart.remove(i)

def update_quantity(item, qty):
    for i in cart:
        if i[0] == item:
            i[2] = qty

def display_bill():
    total = 0
    print("Item  Price  Qty  Total")
    for i in cart:
        t = i[1] * i[2]
        total += t
        print(i[0], i[1], i[2], t)
    print("Total Bill =", total)

# Example
add_item("Pen",10,2)
add_item("Book",50,1)
update_quantity("Pen",3)
remove_item("Book")
display_bill()
Item  Price  Qty  Total
Pen 10 3 30
Total Bill = 30
