A kód tisztasága, olvashatósága nem csak szemantikai, de szintaktikai értelemben is fontos. Minden nyelvnek megvannak a maga „nyelvtani”, szintaktikai előírásai, amit a fordító be is tartat. Azonban ezen túl megvannak azok az (íratlan) szabályai is, amiket már nem a fordító feladata betartatni.

Ezek olyan kódformázási szabályok, amelyek több szinten lehetnek definiálva. Egyrészt (többé-kevésbé) egyezményesen egy-egy nyelv szintjén, aztán lehetnek vállalati esetleg osztály és projekt szinten is.
Például a [Linux kernelkez tartozó előírások](https://01.org/linuxgraphics/gfx-docs/drm/process/coding-style.html) - többek között - 8 szóköznyi behúzást írnak elő és maximum 80 karakter széles sorokat. A gondolat emögött, hogy maximum három blokk mélységű szerkezet fogadható el, amikor is már a sor 30%-át teszi ki a behúzás. Ennél több behúzás esetén már nem sok hely marad a kódnak.

A Java nyelvhez is van(nak) kódformázási előírás(ok), amelyek egy része teljesen általános. Pl. a csomagnevek kisbetűsek, az osztály nevek mindig nagybetűvel kezdődnek (a fejlesztői környezetek ezt például általánosan számon kérik), a metódusnevek pedig kis betűvel kezdődnek továbbá a szóösszetételeknél nagybetűket használunk pl. `metódusNév`.

A tárgy során használjuk a [Google által összeállított kódformázási előírásokat (Google Java Style Guide)](https://google.github.io/styleguide/javaguide.html). 
Ez persze olyan eseteket is lefed, amelyek a tárgy során nem valószínű, hogy előfordulnak, a behúzás tekintetében pedig személy szerint inkább a 4 karakter szélességet javaslom.