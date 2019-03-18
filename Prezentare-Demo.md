* Pe Redux tinem date care vin din exterior (API calls) + indicatorii de progress de comunicatie (loading/saving)
* In state-ul componentelor tinem date specifice instantei de componenta - input utilizator, pagina curenta, ...
* Imi propun sa cachez (cat mai mult timp) datele care vin din exterior, iar daca se adauga/modifica sa le invalidez/resetez. Daca entitatile se modifica pe server, trebuie sa fiu notificat si sa actualizez store-ul redux
* Daca entitatile sunt sterse pe server, pe client ma intereseaza cel putin sa actualizez referinta unde este entitatea folosita
* Componentele trebuie sa fie independente (si intre ele si fata de redux). Librarii de componente. Portal.
* 