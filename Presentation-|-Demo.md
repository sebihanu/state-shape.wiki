### Ipoteze
* Pe Redux tinem date care vin din exterior (API calls) + indicatorii de progress de comunicatie (loading/saving)
* In state-ul componentelor tinem date specifice instantei de componenta - input utilizator, pagina curenta, ...
* Imi propun sa cachez (cat mai mult timp) toate datele care vin din exterior, iar daca se adauga/modifica sa le invalidez/resetez. Daca entitatile se modifica pe server, trebuie sa fiu notificat si sa actualizez store-ul redux
* Daca entitatile sunt sterse pe server, pe client ma intereseaza cel putin sa actualizez referinta unde este entitatea folosita
* Componentele trebuie sa fie independente (si intre ele si fata de redux). Librarii de componente. Portal.
* Aplicatia React trebuie sa lucreze cu api-uri existente. Nu se vor modifica API-urile.(pentru sincronizare)

### DEMO
* reduxApiMiddleware + actions/thunks
  * in thunks verific daca datele sunt in redux 
  * pentru liste retin ordinea elementelor intr-un obiect cu cheia = un string serializat pe baza criteriilor de filtrare/ordonare
  * apiType = 'list' / 'command'
  * key - generat in actions si folosit in reducers
  * commandCallback
  * normalize pentru load_list, load_entity. schemas.js
* reducers
  * entities reducer - merge strategy. TODO benchmark pentru lodash.merge
  * reducer pentru listele care retin ordinea pentru invalidarea lor

* https://github.com/sebihanu/state-shape/tree/presentation-0319

### TODOS:
* strategii de actualizare a datelor normalizate https://github.com/tommikaikkonen/redux-orm
* https://redux.js.org/recipes/using-immutablejs-with-redux
* benchmarks

