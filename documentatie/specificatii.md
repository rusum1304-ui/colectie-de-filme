# Documentatie Tehnica - Arhitectura Datelor

## Specificatii de stocare
Aplicatia utilizeaza o structura de stocare locala bazata pe fisiere text serializate in format JSON. Aceasta abordare elimina necesitatea unei baze de date relationale complexe, asigurand o viteza ridicata de incarcare si portabilitate maxima a colectiei de filme.

## Structura obiectului Film
Fiecare inregistrare din catalog contine urmatoarele campuri tipizate:
* **Titlu:** String (text)
* **Gen:** String (valoare predefinita din lista ComboBox)
* **An:** Integer (valoare numerica)
* **Regizor:** String (text)
* **Nota:** Float / Integer (scara 1-10)
* **Comentariu:** String (text extins pentru recenzie)
