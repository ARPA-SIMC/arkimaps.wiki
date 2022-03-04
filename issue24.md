# Gestione delle precipitazioni

Tentativo di sintetizzare i vari ragionamenti in [#24](/ARPA-SIMC/arkimaps/issues/24) e [#17](/ARPA-SIMC/arkimaps/issues/17) in una strategia implementativa.


## COSMO

Se è presente la snow-fall convettiva, sommarla alla large-scale usando libsim. Altrimenti usare direttamente la large scale.

Per sommare c'è il comando:
```
vg6d_transform --output-variable-list=B13205 snow_ls_conv.grib snow_total.grib
```

 * se il comando non trova uno dei due ingredienti, non esce niente, per cui si deve gestire esternamente il fallback alla sola componente large scale, che in grib1 ha `indicatorOfParameter` 79 da tabella WMO
 * se il comando funziona, il risultato è un grib1 con `indicatorOfParameter` locale nonstandard 153 (v. B13205 in `/usr/share/libsim/vargrib2bfr.csv`), di ignoto inventore, forse l'area di qualità dell'aria
 * **TODO** la tabella libsim di cui sopra deve essere estesa con i corrispondenti parametri grib2 che si spera esistano nelle tabelle standard WMO

## ECMWF

Decumulare la total snow con libsim ([#17](/ARPA-SIMC/arkimaps/issues/17)).

**TODO**: comando di libsim

## Entrambi

Ri-cumulare con libsim? Non avevamo appena decumulato?

