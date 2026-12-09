# Ügyfélszolgálat

## Brief

Az ügyfélszolgálat az ügyintézők hozzáférését és központonkénti csapatbeosztását kezeli. Az egyik kliens az ügyintéző, a másik az ügyfélszolgálati vezető számára készül.

## Goal

Az ügyintéző azonosítóval küldhet belépési kérelmet, és követheti az elbírálást. Az ügyfélszolgálati vezető egy helyen láthatja a kérelmeket és a hozzárendeléseket. A két kapcsolat sorrendje **ügyintéző → támogatási csapat → ügyfélszolgálati központ**.

## MVP

- **Belépési kérelem.** Az ügyintéző megadja az azonosítóját és elküldi a kérelmét. A kérelem függő állapotba kerül. A jelentkező a saját kliensében látja, hogy a kérelme függő, jóváhagyott vagy elutasított. A jelszókezelés későbbi feladat.
- **Elbírálás.** Az ügyfélszolgálati vezető a függő kérelmek listájából kiválaszt egy kérelmet, majd jóváhagyja vagy elutasítja. Az elbírált kérelem kikerül a függő listából.
- **A hozzárendelési helyek kezelése.** Az ügyfélszolgálati vezető létrehozhat új **támogatási csapat** rekordot, és módosíthatja az alapadatait. Minden ilyen rekord pontosan egy **ügyfélszolgálati központ** rekordhoz tartozik, amelyet listából választ ki. Csak olyan **támogatási csapat** rekord törölhető, amelyhez nincs jelentkező hozzárendelve.
- **A jelentkezők hozzárendelése.** Egy jóváhagyott jelentkezőhöz legfeljebb egy **támogatási csapat** rendelhető. Az ügyfélszolgálati vezető létrehozhatja, törölheti vagy lecserélheti a hozzárendelést. Azok a jóváhagyott jelentkezők, akiknek nincs hozzárendelésük, külön listában láthatók. Ha van hozzárendelés, abból a **ügyfélszolgálati központ** is megállapítható.
- **Közös állapot.** A két kliens ugyanazzal a backenddel kommunikál, és ugyanonnan olvassa a kérelmek állapotát.
