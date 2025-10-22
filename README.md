# prekladac2.0import string
import tkinter as tk
from tkinter import ttk, messagebox

# --- Nastavení map pro kódování a dekódování ---
pismena = string.ascii_lowercase
znaky = string.punctuation

encode_map = {p: z for p, z in zip(pismena, znaky)}
decode_map = {z: p for p, z in encode_map.items()}


def process_text(mode, text):
    """Zpracuje text podle zvoleného režimu (kódování/dekódování)."""
    text = text.strip().lower()
    result = ""

    if not text:
        messagebox.showwarning("Pozor", "Zadej prosím nějaký text!")
        return ""

    if mode == "k":  # Kódování
        for znak in text:
            if znak in encode_map:
                result += encode_map[znak]
            elif znak == " ":
                result += " "
            else:
                result += znak
    elif mode == "d":  # Dekódování
        for znak in text:
            if znak in decode_map:
                result += decode_map[znak]
            elif znak == " ":
                result += " "
            else:
                result += znak
    return result


def start_process():
    """Zeptá se uživatele na režim a provede převod."""
    text = entry_text.get("1.0", tk.END).strip()
    if not text:
        return

    # Zeptá se uživatele, co chce dělat
    answer = messagebox.askquestion(
        "Zvol akci",
        "Chceš text KÓDOVAT? (Zvol 'Ne' pro DEKÓDOVÁNÍ)",
        icon="question"
    )

    if answer == "yes":
        mode = "k"
    else:
        mode = "d"

    result = process_text(mode, text)
    result_text.delete("1.0", tk.END)
    result_text.insert(tk.END, result)

    # Nabídne okamžitou opačnou akci
    again = messagebox.askyesno("Další akce", "Chceš převést výsledek zpět?")
    if again:
        reversed_mode = "d" if mode == "k" else "k"
        new_text = process_text(reversed_mode, result)
        entry_text.delete("1.0", tk.END)
        entry_text.insert(tk.END, result)
        result_text.delete("1.0", tk.END)
        result_text.insert(tk.END, new_text)


# --- GUI rozhraní ---
root = tk.Tk()
root.title("Kódovač / Dekódovač")
root.geometry("550x450")
root.resizable(False, False)

# --- Styl pozadí (tmavě modrý motiv) ---
bg_color = "#0d1b2a"   # tmavě modrá (hlavní pozadí)
fg_color = "#ffffff"   # jasně bílý text
accent_color = "#1b263b"  # o něco světlejší tmavě modrá pro kontrast

root.configure(bg=bg_color)

# --- Styl prvků ---
style = ttk.Style()
style.theme_use("clam")

style.configure("TFrame", background=bg_color)
style.configure("TLabel", background=bg_color, foreground=fg_color, font=("Segoe UI", 11, "bold"))
style.configure("TButton", background=accent_color, foreground=fg_color, font=("Segoe UI", 10, "bold"))
style.map("TButton",
          background=[("active", "#415a77"), ("disabled", "#2e3b4e")],
          foreground=[("active", "#ffffff")])

# --- Vstupní rámec ---
frame_input = ttk.Frame(root, padding=10)
frame_input.pack(fill="both", expand=True)

ttk.Label(frame_input, text="Vlož text pro kódování / dekódování:").pack(anchor="w")
entry_text = tk.Text(
    frame_input,
    height=6,
    bg="#1b263b",
    fg="#ffffff",
    insertbackground="white",
    relief="flat",
    font=("Consolas", 12),
    wrap="word"
)
entry_text.pack(fill="both", expand=True, pady=5)

# --- Tlačítko ---
frame_buttons = ttk.Frame(root, padding=10)
frame_buttons.pack()
ttk.Button(frame_buttons, text="🔁 Zpracuj text", command=start_process).pack(pady=5)

# --- Výstupní rámec ---
frame_output = ttk.Frame(root, padding=10)
frame_output.pack(fill="both", expand=True)

ttk.Label(frame_output, text="Výsledek:").pack(anchor="w")
result_text = tk.Text(
    frame_output,
    height=6,
    bg="#1b263b",
    fg="#ffffff",
    insertbackground="white",
    relief="flat",
    font=("Consolas", 12),
    wrap="word"
)
result_text.pack(fill="both", expand=True, pady=5)

# --- Spuštění aplikace ---
root.mainloop()
