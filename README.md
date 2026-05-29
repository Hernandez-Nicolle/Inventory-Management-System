import tkinter as tk
from tkinter import ttk, messagebox


inventory = []  # ✅ No default products


root = tk.Tk()
root.title("Inventory System")
root.geometry("700x500")
root.configure(bg="#f2f2f2")


navbar = tk.Frame(root, bg="#dddddd", height=40)
navbar.pack(fill="x")

container = tk.Frame(root, bg="#f2f2f2")
container.pack(fill="both", expand=True)


def show_frame(frame):
    for widget in container.winfo_children():
        widget.destroy()
    frame()


def dashboard_page():
    frame = tk.Frame(container, bg="#f2f2f2")
    frame.pack(fill="both", expand=True)

    summary_frame = tk.Frame(frame, bg="white", bd=1, relief="solid", padx=10, pady=10)
    summary_frame.pack(padx=20, pady=20, fill="x")

    tk.Label(summary_frame, text="SUMMARY", font=("Arial", 14, "bold"), bg="white").pack(anchor="w")

    cards = tk.Frame(summary_frame, bg="white")
    cards.pack(fill="x")

    def card(title, value):
        c = tk.Frame(cards, bg="#eeeeee", bd=1, relief="solid", padx=10, pady=10)
        c.pack(side="left", expand=True, fill="both", padx=5)
        tk.Label(c, text=title, bg="#eeeeee").pack()
        tk.Label(c, text=value, font=("Arial", 14, "bold"), bg="#eeeeee").pack()

    total_products = len(inventory)
    total_value = sum(i["price"] * i["quantity"] for i in inventory)
    low_stock = sum(1 for i in inventory if i["quantity"] < 5)

    card("Total Products", total_products)
    card("Total Value", f"${total_value}")
    card("Low Stock", low_stock)


def add_update_page():
    frame = tk.Frame(container, bg="white", bd=1, relief="solid", padx=20, pady=20)
    frame.pack(padx=20, pady=20)

    tk.Label(frame, text="Add / Update Product", font=("Arial", 14, "bold"), bg="white").pack()

    form = tk.Frame(frame, bg="white")
    form.pack(pady=10)

    tk.Label(form, text="Name:", bg="white").grid(row=0, column=0)
    name = tk.Entry(form)
    name.grid(row=0, column=1)

    tk.Label(form, text="Price:", bg="white").grid(row=1, column=0)
    price = tk.Entry(form)
    price.grid(row=1, column=1)

    tk.Label(form, text="Quantity:", bg="white").grid(row=2, column=0)
    qty = tk.Entry(form)
    qty.grid(row=2, column=1)

    def add_product():
        try:
            inventory.append({
                "name": name.get(),
                "price": float(price.get()),
                "quantity": int(qty.get())
            })
            messagebox.showinfo("Success", "Product added!")
        except:
            messagebox.showerror("Error", "Invalid input")

    def update_stock():
        for item in inventory:
            if item["name"].lower() == name.get().lower():
                item["quantity"] += int(qty.get())
                messagebox.showinfo("Updated", "Stock updated")
                return
        messagebox.showerror("Error", "Product not found")

    tk.Button(frame, text="Add", command=add_product).pack(side="left", padx=10)
    tk.Button(frame, text="Update", command=update_stock).pack(side="left")

# ================== VIEW INVENTORY ==================
def view_page():
    frame = tk.Frame(container)
    frame.pack(fill="both", expand=True)

    search_var = tk.StringVar()

    search_frame = tk.Frame(frame)
    search_frame.pack()

    tk.Entry(search_frame, textvariable=search_var).pack(side="left")
    
    columns = ("Name", "Price", "Qty")
    tree = ttk.Treeview(frame, columns=columns, show="headings")

    for col in columns:
        tree.heading(col, text=col)

    tree.pack(fill="both", expand=True)

    def load():
        tree.delete(*tree.get_children())
        for i in inventory:
            tree.insert("", "end", values=(i["name"], i["price"], i["quantity"]))

    def search():
        tree.delete(*tree.get_children())
        for i in inventory:
            if search_var.get().lower() in i["name"].lower():
                tree.insert("", "end", values=(i["name"], i["price"], i["quantity"]))

    def delete_item():
        selected = tree.selection()
        if not selected:
            messagebox.showwarning("Warning", "Select a product to delete")
            return

        values = tree.item(selected[0])["values"]
        name, price, qty = values

        if not messagebox.askyesno("Confirm", f"Delete '{name}'?"):
            return

        for item in inventory:
            if (item["name"] == name and 
                item["price"] == price and 
                item["quantity"] == qty):
                inventory.remove(item)
                break

        load()
        messagebox.showinfo("Deleted", "Product removed successfully")

    tk.Button(search_frame, text="Search", command=search).pack(side="left")
    tk.Button(search_frame, text="All", command=load).pack(side="left")
    tk.Button(search_frame, text="Delete", command=delete_item).pack(side="left")

    load()


def report_page():
    frame = ttk.Frame(container, padding=15)
    frame.pack(fill="both", expand=True)

    ttk.Label(frame, text="Inventory Value & Reports", font=("Arial", 14, "bold")).pack()

    total_value = sum(i["price"] * i["quantity"] for i in inventory)
    ttk.Label(frame, text=f"Total Inventory Value: ${total_value}").pack(anchor="w", pady=10)

    ttk.Label(frame, text="Product Breakdown", font=("Arial", 10, "bold")).pack(anchor="w")

    if not inventory:
        ttk.Label(frame, text="No products available").pack(anchor="w")
    else:
        for i in inventory:
            ttk.Label(frame, text=f"• {i['name']}: ${i['price'] * i['quantity']}").pack(anchor="w")


tk.Button(navbar, text="Dashboard", command=lambda: show_frame(dashboard_page)).pack(side="left", padx=5)
tk.Button(navbar, text="Add/Update", command=lambda: show_frame(add_update_page)).pack(side="left", padx=5)
tk.Button(navbar, text="View", command=lambda: show_frame(view_page)).pack(side="left", padx=5)
tk.Button(navbar, text="Reports", command=lambda: show_frame(report_page)).pack(side="left", padx=5)

# Start with dashboard
show_frame(dashboard_page)

# Run app
root.mainloop()
