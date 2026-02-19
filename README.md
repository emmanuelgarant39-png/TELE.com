import tkinter as tk
from tkinter import messagebox

ventes = []
taux = 2350   # 1$ = 2350 FC

# ajouter
def ajouter():
    if entry_nom.get() and entry_numero.get() and entry_montant.get():
        ventes.append([entry_nom.get(), entry_numero.get(), float(entry_montant.get())])
        messagebox.showinfo("Succès", "Vente enregistrée")
        entry_nom.delete(0, tk.END)
        entry_numero.delete(0, tk.END)
        entry_montant.delete(0, tk.END)
        entry_nom.focus()
    else:
        messagebox.showerror("Erreur", "Remplir tous les champs")

# rechercher
def rechercher():
    resultat.delete("1.0", tk.END)
    for v in ventes:
        if v[0] == entry_recherche.get():
            fc = v[2]
            dollar = round(fc / taux, 2)
            resultat.insert(tk.END, f"{v[0]} | {v[1]} | {fc} FC | {dollar} $\n")

# modifier
def modifier():
    for v in ventes:
        if v[1] == entry_numero.get():
            v[0] = entry_nom.get()
            v[2] = float(entry_montant.get())
            messagebox.showinfo("Succès", "Modifié")

# supprimer
def supprimer():
    for v in ventes:
        if v[1] == entry_numero.get():
            ventes.remove(v)
            messagebox.showinfo("Succès", "Supprimé")
            break

# quitter
def quitter():
    messagebox.showinfo("Information", "Merci d'avoir utilisé nos services")
    fenetre.destroy()

# descendre avec Enter
def suivant1(e): entry_numero.focus()
def suivant2(e): entry_montant.focus()
def suivant3(e): ajouter()

# fenêtre
fenetre = tk.Tk()
fenetre.title("Gestion ventes crédit")
fenetre.geometry("450x500")

tk.Label(fenetre, text="Nom").pack()
entry_nom = tk.Entry(fenetre)
entry_nom.pack()

tk.Label(fenetre, text="Numéro").pack()
entry_numero = tk.Entry(fenetre)
entry_numero.pack()

tk.Label(fenetre, text="Montant en FC").pack()
entry_montant = tk.Entry(fenetre)
entry_montant.pack()

tk.Label (fenetre, text="Montant en $").pack()
entry_montant = tk.Entry(fenetre)
entry_montant.pack()

entry_nom.bind("<Return>", suivant1)
entry_numero.bind("<Return>", suivant2)
entry_montant.bind("<Return>", suivant3)

tk.Button(fenetre, text="Ajouter", command=ajouter).pack()
tk.Button(fenetre, text="Modifier", command=modifier).pack()
tk.Button(fenetre, text="Supprimer", command=supprimer).pack()

tk.Label(fenetre, text="Recherche nom").pack()
entry_recherche = tk.Entry(fenetre)
entry_recherche.pack()
tk.Button(fenetre, text="Rechercher", command=rechercher).pack()

tk.Button(fenetre, text="Quitter", command=quitter).pack()

resultat = tk.Text(fenetre, height=8)
resultat.pack()

entry_nom.focus()

fenetre.mainloop()
# TELE.com
gestion des ventes des crédits
