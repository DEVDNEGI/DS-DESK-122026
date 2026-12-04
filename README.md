# DS-DESK-122026

import tkinter as tk

window = tk.Tk()
window.title("My Calculator")
window.geometry("300x400")

display = tk.Entry(
    window,
    font=("Arial", 22),
    justify="right"
)
display.pack(fill="x", padx=10, pady=20)

def click(value):
    display.insert(tk.END, value)

def calculate():
    try:
        result = eval(display.get())
        display.delete(0, tk.END)
        display.insert(0, str(result))
    except:
        display.delete(0, tk.END)
        display.insert(0, "Error")

def clear():
    display.delete(0, tk.END)

buttons = [
    ("7", "8", "9", "/"),
    ("4", "5", "6", "*"),
    ("1", "2", "3", "-"),
    ("C", "0", "=", "+")
]

for row in buttons:
    frame = tk.Frame(window)
    frame.pack(expand=True, fill="both")

    for item in row:
        if item == "=":
            command = calculate
        elif item == "C":
            command = clear
        else:
            command = lambda x=item: click(x)

        tk.Button(
            frame,
            text=item,
            font=("Arial", 18),
            command=command
        ).pack(side="left", expand=True, fill="both")

window.mainloop()

