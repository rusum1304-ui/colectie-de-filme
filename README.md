# Colectie de Filme (v1.0)

## Descrierea aplicatiei
Colectie de Filme este o aplicatie desktop conceputa pentru catalogarea, gestionarea si recenzarea productiilor cinematografice personale. Sistemul permite utilizatorilor sa isi organizeze eficient biblioteca media prin stocarea detaliilor structurate despre fiecare film, oferind o solutie digitala pentru monitorizarea vizionarilor si salvarea impresiilor critice.

## Functionalitati principale
* **Gestiune structurata:** Adaugarea, editarea si stergerea inregistrarilor continand titlul, genul cinematografic, anul lansarii si regizorul.
* **Sistem de evaluare:** Evaluarea productiilor prin acordarea de note si introducerea de comentarii sau recenzii text extinse.
* **Filtrare si sortare:** Filtrarea rapida a filmelor dupa gen sau regizor si sortarea catalogului in functie de anul lansarii sau nota primita.
* **Persistenta datelor:** Salvarea automata a intregii colectii local, asigurand accesul la date la fiecare repornire a aplicatiei.

## Interfata Utilizator (UI)
Interfata grafica este proiectata pe baza unui model ergonomic si intuitiv, fiind impartita in trei zone operationale:

1. **Panoul de introducere a datelor (Stanga/Sus):**
   * Casete de text dedicate pentru introducerea elementelor text: `Titlu`, `An` si `Regizor`.
   * Un meniu de selectie de tip Dropdown (ComboBox) pentru alegerea rapida a `Genului` (Actiune, Drama, Comedie etc.).
   * Un selector numeric sau componenta de tip slider pentru acordarea `Notei` (pe o scara de la 1 la 10).

2. **Zona de recenzii si vizualizare (Centru):**
   * O caseta de text extinsa (`TextArea`) destinata redactarii sau vizualizarii `Comentariului` aferent filmului selectat.
   * Un tabel principal sau o lista centrala (`DataGrid / ListBox`) care afiseaza centralizat toate filmele salvate din colectie.

3. **Panoul de control si actiuni (Jos):**
   * Butoane mari pozitionate simetric pentru operatiunile de baza: `Adauga film`, `Salveaza modificari`, `Sterge` si `Curata campuri`.

### Caracteristici tehnice:
* Interfata grafica construita nativ
* Filtrare dinamica dupa gen cinematografic
* Stocare persistenta in fisiere structurate
