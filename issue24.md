# Gestione delle precipitazioni

Tentativo di sintetizzare i vari ragionamenti in [#24](/ARPA-SIMC/arkimaps/issues/24) e [#17](/ARPA-SIMC/arkimaps/issues/17) in una strategia implementativa.


## COSMO

Se è presente la snow-fall convettiva, sommarla alla large-scale usando libsim. Altrimenti usare direttamente la large scale.

**TODO**: comando di libsim

## ECMWF

Decumulare la total snow con libsim ([#17](/ARPA-SIMC/arkimaps/issues/17)).

**TODO**: comando di libsim

## Entrambi

Ri-cumulare con libsim? Non avevamo appena decumulato?

