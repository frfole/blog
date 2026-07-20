+++
title = "Tvorba panoram"
template = "blog-page.html"
date = 2026-07-20
+++

## Trocha historie

Asi před rokem jsem si začal hrát s ideou tvorby vlastních street-level fotek, protože jsem už nevěděl kam jezdit na kole, a jejich zveřejňovaní pod permisivní licenci, aby šli použít ke zkvalitnění OpenStreetMap.
Nejprve jsem zkoušel držet telefon v jedné ruce a druhou ovládat kolo na nefrekventovaných cestách. Bohužel jejich kvalita nebyla nic moc a také to nebylo praktické.
Následně jsem nastoupil do práce a byl jsem línej jezdit na kole.

Nedávno se opět ve mně objevila chuť pro tvorbu panoramat a odhodlal jsem se v tom začít správně.
Začal jsem rozhodnutím, že si pořídím akční kameru (Lamax X9.2), a navržením postupu pro zpracování záznamu, abych je mohl nějak systematicky a logicky zveřejňovat dle mých požadavků.
Následně jsem pořídil testovací záběry, abych vyzkoušel a implementoval můj postup.

Můj postup, popsaný níže, funguje a byl jsem s ním schopný [zveřejnit](https://www.mapillary.com/app/user/frfole?lat=50.29135764601514&lng=16.105124833351283&z=12.325785289661418) asi 10 tisíc fotek z Opočno a jeho blízkého okolí, ale našel jsem několik problémů.

## Aktuální postup

Mým hlavním požadavek bylo, aby rozmazávání obličejů, značek apod. probíhalo na mém počítači před nahráním. Dále jsem potřeboval doplnit polohu a čas k záznamu, protože kamera nemá GPS a jejímu času jsem nevěřil.

Můj postup je následující:
1. záznam trasy pomocí akční kamery (2,7K/30 FPS) a telefonu (GPX track)
2. extrakce snímků z videa
    - pomocí FFmpeg jsem vybral snímky, které by měli mít největší kvalitu
    - `ffmpeg -skip_frame nokey -i src.mov -fps_mode vfr -qmin 1 -qmax 1 -qscale:v 1 -frame_pts true 'frames/%06d.jpeg'`  
3. označení objektů k rozmazání
    - `labelme --labels blur frames`
4. rozmazání označených objektů
    - pomocí Python skriptu, který jsem nechal vygenerovat AI
5. doplnění času k jednotlivým snímkům
    - opět pomocí Python skriptu od AI
    - na základě manuálně zadaných dat o snímku, kde je vidět skutečný čas
6. doplnění polohy k snímkům
    - `mapillary_tools process --geotag_source gpx --geotag_source_path track.gpx --overwrite_EXIF_gps_tag --overwrite_EXIF_direction_tag --overwrite_EXIF_orientation_tag frames`
7. odstranění vybraných snímků
8. zveřejnění
    - `mapillary_tools upload frames`

K ulehčení práce jsem si napsal Python skript, abych si nemusel všechny příkazy a postup pamatovat.

### Problémy tohoto postupu

Během několika záznamů jsem objevil pár chyb, chybějících věcí a funkcí, které by bylo dobré mít.

1. Záznam
    1. Kvalita záznamu videa ~je~ byla špatná, než jsem přidal vlajky `-qmin 1 -qmax 1 -qscale:v 1` do FFmpeg příkazu.
    2. Beru snímky příliš často (2krát za sekundu, tedy zhruba jeden na tři metry).
    3. Mám pouze paměť na asi dvě hodiny záznamu.
    4. Nemám 360° kameru.
    5. Trasu, kterou chci zaznamenat, si musím pamatovat. Nemám snadno přístupnou navigaci.
2. Nástroj Labelme není úplně vhodný
    1. Přiblížení se pro moje potřeby chová špatně, je perzistentní a pro každý snímek zvlášť.
    2. Přiblížení není zachováno pro další obrázek.
    3. Posun při přiblížení není zachovaný.
    4. Chybí přiblížený náhled pro okolí myši a možnost zmenšit citlivost pro přesnější označení.
    5. Nemá integrovaný blur a tedy výsledek je vidět až po spuštění skriptu pro blur.
3. Skript pro rozmazání
    1. Pro ověření výsledků je třeba obrázky manuálně otevřít.
4. Doplnění času
    1. Čas beru pouze z jednoho snímku a nepředpokládám drift času na kameře (podle dvou 14 min záznamů má nulový drift).
    2. Označení času snímku by mělo být součástí procesu značkování.
    3. Pořizuji málo snímků s časem, protože kamera dělí záznamy po dvaceti minutách.
    4. Neřeším jaké časové pásmo používám.
5. Doplnění lokace a rotace
    1. Mám malou přesnost polohy, což je vidět hlavně při mapování zastavěných oblastí. V budoucnu bych chtěl vyřešit GNSS modulem a dGPS/RTK)
    2. Mám málo bodů polohy.
    3. Nezpracovávám obraz pro zvýšení přesnosti a určení správné rotace.
    4. Program interně používá lineární interpolaci.
    5. Neupravuji GPX trasu, aby byla více správně.
    6. Neupravuji finální polohu snímku, aby seděla.
6. Anonymizace
    1. Není integrovaná ve značkování.
7. Zveřejnění
    1. Máme pomalý internet (asi 140 kB/s uplink).
    2. Nahraná data systematicky neuchovávám.
    3. Nemám kontrolu nad nahranými daty.
8. Celkově
    1. Mohu zpracovávat pouze jeden záznam. Teoreticky bych mohl používat jinou složku pro snímky.
    2. Nemám skoro žádnou organizaci dat.
    3. Neprovádím žádnou kontrolu dat
9. Ostatní
    1. Nemám automatickou detekci obličejů, značek, apod.
    2. ~Nemám sepsáno, jak zpracovávám data.~

### Pozitiva

1. Přijde mi, že kolo je dobrý kompromis, mezi cenou, kvalitou, prostupností a rychlostí, ale žádný jiný způsob jsem nezkoušel.
2. V Labelme a imv, který používám pro procházení obrázku, lze rychle přeskakovat mezi snímky.
3. Mám skript, abych si nemusel pamatovat kroky a příkazy.
4. Vše funguje.
5. Mám silnou kontrolu nad daty.
6. Umožňuji zlepšovat mapy a dostupnost informací.
7. Jsem schopný pokrýt místa, které by autem nešly.
8. Mám důkazní materiál v případě nehody.
9. Mám pohyb a jsem venku.
10. Nutím se objevovat okolí.
11. Vím, co lze na zlepšit.

## Nový postup

Do budoucnosti bych chtěl vytvořit aplikaci, která by většinu mých dosavadních problémů vyřešila a zefektivnila.

Má architektura pro tento nový postup se asi bude skládat se serveru, kde bude probíhat ukládání dat v object-storage (RustFS) a databázi (PostgreSQL) a jejich zpracování. Pro uživatelské rozhraní bude nativní aplikace, asi v Rustu, která bude interagovat se serverem, asi opět v Rustu, jež bude poskytovat přístup k datům.

Dále bych chtěl hostovat vlastní instanci Panoramaxu.

Zároveň mám pár zajímavých nápadů na vylepšení:
1. Vytvořit databázi common pointů, bodů, které lze vidět z několika míst a lze je použít k přesnějšímu určení polohy.
2. Naučit model pro detekci zájmových bodů (dopravní značky, ...).
