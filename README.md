# Magnetické pole a kompas

Interaktívna simulácia na vyučovanie: ako železné predmety deformujú magnetické pole Zeme a odkláňajú strelku kompasu.

**Spustiť:** https://radovargic.github.io/magneticke-pole-a-kompas/

- Predmety aj kompas sa dajú ťahať po ploche 12 m × 8 m.
- Šesť tvarov prierezu, plné aj duté, s nastaviteľnou veľkosťou, otočením, hrúbkou steny a relatívnou permeabilitou.
- Nastaviteľná horizontálna zložka poľa Zeme a smer geomagnetického severu.
- Hustota siločiar zodpovedá veľkosti magnetickej indukcie B.

Všetko beží v prehliadači, bez servera a bez knižníc. Lokálne stačí otvoriť `index.html`.

## Model

Rieši sa 2D rovnica ∇·(μ∇φ) = 0 metódou konečných objemov na mriežke 241 × 161, metódou združených gradientov s predpodmienením (neúplný Choleského rozklad).
Siločiary sú vrstevnice prúdovej funkcie vypočítanej z tokov cez steny buniek.

## Presnosť a obmedzenia

- Pri plnom valci s priemerom 2 m sa pole v okolí líši od analytického riešenia pre neohraničený priestor približne o 5 až 6 %, najmä preto, že na okraji oblasti je predpísané rovnomerné pole.
- Pole v dutine je v porovnaní s analytickým riešením nadhodnotené: pri stene 0,1 m asi o 40 %, pri stene 0,5 m asi o 13 %.
- Predmety sú nekonečne vysoké stĺpy. Model nezahŕňa saturáciu, remanenciu ani časový pohyb strelky.
