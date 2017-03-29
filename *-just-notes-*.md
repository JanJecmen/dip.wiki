

- constant folding: nedelaj propagation, jenom ciste folding: symbol se najde a zkusi foldnout, call foldne vsechny argumenty a provede call (jen pro dany fce), jinak pokud je to dost maly...

- guard_fun_: tahnou s sebou cenv, v nem hledaji jestli neco neprekryva (plus ruzny option atp.); do rir bude potreba zrusit guardy, pri kompilaci si vytvorit env, pak misto generovani guardu zkontrolovat, jestli jde inline

- co ma gnur a nema rir: operace (&, |), switch, math1, :

- non-local break a next: priklad

```
function () {
    while (T) {
         f(if (a) break else 25)
    }
}
```


- historie zrychleni
- sync a pr
- kde rir ztraci na gnur (kde se alokuje)

