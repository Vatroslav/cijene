---
verified:
  - by: claude/opus-5.6
    at: 2026-12-29T10:39:00+01:00
    how: samo KTC - runovi 52343320826 i 52390790506 (28.12.) prošli za sve tri poslovnice s cjenikom od 28.12.; check-host.net na ktc.hr/cjenici s 15 lokacija izvan Hrvatske 29.12. - svih 15 vraća 200; s PC-a 200.
  - by: claude/opus-5.6
    at: 2026-12-27T18:59:00+01:00
    how: samo KTC - ktc.hr/cjenici s PC-a u Hrvatskoj 200 (Cloudflare čvor ZAG, bez predmemorije) i fetch_ktc za PJ-41, PJ-73 i PJ-8B preuzima CSV od 27.12.; check-host.net s 15 lokacija izvan Hrvatske - 12 puta 522, 3 puta istek veze; runovi 52117905464, 52145013358 i 52148142129 (522 za sve tri poslovnice).
  - by: claude/opus-5.6
    at: 2026-12-24T22:15:48+01:00
    how: plodine.hr/info-o-cijenama (ZIP za svaki dan 25.11.-24.12.); ZIP-ovi od 17., 18. i 24.12. - staro ime CSV-a 17.12., novo od 18.12., 24.12. na svih 162 datoteka; python scripts/fetch.py nakon popravka (5/5 glavna, 9/9 akcije, sve s cjenikom 24.12.); run 51638213817 (provjera pala na Plodine).
  - by: claude/opus-5.5
    at: 2026-12-15T10:00:00+01:00
    how: konzum.hr/cjenici?date= za 6.-15.12. (svih 12 stranica po danu) - staro ime datoteke do 8.12., novo od 9.12. na svim linkovima; CSV 0208 od 8., 9. i 15.12.; python scripts/fetch.py nakon popravka (5/5 glavna, 9/9 akcije, sve s cjenikom 15.12.); Konzum 34024 artikla, 5528 na akciji (8.12. 34437 i 5157); run 49501099033 (provjera pala na Konzum).
  - by: claude/opus-5.5
    at: 2026-12-08T21:10:00+01:00
    how: lidl.hr/c/cijene/s10073252 - 3126 CSV linkova, staro ime do 1.12., novo (OIB_Supermarket_240_..._20261208_0715.csv) od 2.12. za 115-116 prodavaonica dnevno; CSV VG 1.12. i 8.12. isto zaglavlje, UTF-8 s BOM-om; python scripts/fetch.py nakon popravka (5/5 glavna, 9/9 akcije, i oba Eurospina s cjenikom 8.12.); run 48135776483 (provjera pala na Lidl).
  - by: claude/opus-5.5
    at: 2026-12-03T09:19:00+01:00
    how: ktc.hr/cjenici za PJ-41, PJ-73 i PJ-8B (prvi novi CSV 27.11., zadnji stari 26.11., uz roba i usluge datoteku); python scripts/fetch.py nakon popravka (5/5 glavna, 7/9 akcije - pala oba Eurospina); eurospin.hr 301 na eurospin.com, ZIP-ovi s eurospin.com/hr-hr/cjenik/ vraćaju 404 i curlom i fetchom u pregledniku; run 47062500961 (provjera pala na KTC Sisak).
  - by: claude/opus-5.5
    at: 2026-11-26T21:35:00+01:00
    how: konzum.hr/cjenici?date=2026-11-26 stranica 1 - linkovi izravno na d2depcln7eup0h.cloudfront.net, nijedan /cjenici/download; python scripts/fetch.py nakon popravka (5/5 glavna, 9/9 akcije); Konzum 0208 cjenik 26.11. 34248 artikala, svi s cijenom, 4305 na akciji; run 45890341154 (provjera pala na Konzum).
  - by: claude/opus-5.5
    at: 2026-11-25T19:12:00+01:00
    how: python scripts/fetch.py nakon popravka Spara i Plodina (5/5 glavna, 9/9 akcije); Spar CSV 87076 i Interspar 8728 od 25.11. (stupac akcije DA/NE, 2258 i 5511 DA, svi s popunjenim MPC-om); Plodine ZIP 25.11. prodavaonica 140 (bazna cijena = sidrena cijena iz ZIP-a 22.11. na svih 38780 zajedničkih šifri; ZIP 23.11. još sa sidrenom); run 45665214312 (provjera pala na Plodine). Konzum, Lidl, Žabac, KTC i Eurospin prolaze 25.11.
stale_after: 2026-12-31T00:00:00+01:00
---

# Zamke izvora cjenika

Kako lanci objavljuju dnevne cjenike i gdje to odstupa od očekivanog. Pročitati prije izmjene
`scripts/fetch.py` ili kad neka trgovina ne prolazi.

17.11.2026. stupile su na snagu nove odluke o objavi cjenika (NN 101/2026, odgođeno s 1.10. u
NN 110/2026). Konzum i Lidl su istog dana promijenili zaglavlja; rok provjere je kratak jer lanci
mogu još dorađivati format.

## Glavna stranica (pet trgovina u Velikoj Gorici)

- **Konzum:** u linku za preuzimanje razmaci smiju biti `+` ili `%20` - 6.10. oba oblika
  rade jednako (zapis od 18.9. da `+` vraća 404 bio je vjerojatno nasumični 404). Isti link
  nasumično vraća 404 i kad datoteka postoji (6.10.: 23 od 62 pokušaja), zato `retry_404`.
  **Od 26.11.2026. linkovi na `/cjenici?date=` vode izravno na CloudFront**
  (`https://d2depcln7eup0h.cloudfront.net/20261126-SUPER,MARINA%20GETALDI%C4%86A%201%2010410%20VELIKA%20GORICA,0208,...CSV`),
  a ne više na `/cjenici/download?title=`. Šifra prodavaonice je i dalje treće polje imena
  datoteke odvojenog zarezom (do 8.12.). Parser prihvaća oba oblika linka. Dva pokretanja 26.11.
  (17:10 i 20:20 UTC) prošla su bez Konzuma, a drugo je srušilo `provjera`.
  **Od 9.12.2026. novo ime datoteke:**
  `20261215-62226620908,HIPERMARKET,MARINA GETALDIĆA 1 10410 VELIKA GORICA,SUPER-0208,ROBA,124111,20261215_0523.CSV`
  - Konzumov OIB naprijed, a šifra prodavaonice ima prefiks formata (`SUPER-0208`). Adresa zna
  imati zarez (7-8 od 570 datoteka), pa se šifra traži kao cijelo polje bilo gdje u imenu, ne po
  položaju. CSV je od istog dana odvojen točka-zarezom i ima novi stupac `ean barkod`; stupac
  `naziv posebnog oblika prodaje` 9.12. još postoji, a 15.12. više ne - parser ga ne koristi.
  Skripta je do 14.12. tiho vukla cjenik od 8.12., a 15.12. je ispao iz prozora od 7 dana i
  `provjera` je pala (run 49501099033) - isti slijed kao Lidl 8.12.
  **Od 17.11.2026. novo zaglavlje**, isti model kao Plodine od 1.10.: nema stupca akcijske
  cijene, najniže cijene u 30 dana ni kategorije. Akcija je `poseban oblik prodaje` = `DA` (uz
  `naziv posebnog oblika prodaje` = "Akcijska prodaja"; 18.11. 4272 od 34153 artikala), a
  `maloprodajna cijena` je tad akcijska cijena. Novi stupac `bazna cijena` jednak je MPC-u u
  22588 redaka - što točno znači nije provjereno, a glavna stranica ga ne koristi.
- **Spar:** Cloudflare vraća 403 zadanom Python User-Agentu; s User-Agentom iz `fetch.py`
  stranica s cjenicima 6.10. radi. Skripta ionako koristi JSON indeks
  `datoteke_cjenici/Cjenik{YYYYMMDD}.json`. CSV je u cp1250 i odvojen s `;`. Do 24.11. MPC je
  bio prazan kad je proizvod na akciji, a akcijska cijena u svom stupcu.
  **Od 25.11.2026. novo zaglavlje**, isti model kao Konzum i Plodine: stupac `mpc za vrijeme
  posebnog oblika prodaje (eur)` nosi oznaku `DA`/`NE`, a `mpc (eur)` je tad akcijska cijena
  (25.11. Spar 2258, Interspar 5511 artikala s `DA`, svi s popunjenim MPC-om). Nema najniže
  cijene u 30 dana ni kategorije; novi stupac je `sidrena cijena (eur)` (broj, ne tekst kao kod
  Lidla), glavna stranica ga ne koristi. Parser čita stupac akcije i kao cijenu i kao oznaku,
  pa radi i ako Spar vrati stari format.
- **Žabac:** HTML stranica `?store=Velika%20Gorica`, datoteke imaju nasumična imena, a datum je
  u naslovu. Nema cijene za jedinicu mjere ni akcijske cijene.
- **Lidl:** od 23.9.2026. cjenici više nisu ZIP na tvrtka.lidl.hr (`/cijene/cijene-u-trgovinama`
  vraća 404, `/cijene` nosi samo mrtve linkove iz kolovoza). Sad je svaki CSV zaseban link na
  `www.lidl.hr/c/cijene/s10073252` (`/explore/assets/webPriceData/hr/Supermarket 240_..._06.10.2026_7.15h.csv`),
  oko 30 dana unatrag za svih 116 prodavaonica, jedan CSV po prodavaonici i danu. Imena imaju
  razmake i dijakritiku, pa se link kodira. Prodavaonica VG = `Supermarket 240_` (Sisak
  `Supermarket 114_`), datum je u imenu CSV-a, CSV je u cp1250 i odvojen zarezom, a isti artikl
  je u više redaka (po barkodu) - ostaje jedan po šifri. CSV od 21.9. objavljen je bez stupca
  `NAZIV` i bez stupaca akcije - Lidlova greška, jednodnevna.
  **Od 17.11.2026. novo zaglavlje:** nema kategorije; `cijena_za_jedinicin_mjere` (Lidlov
  tipfeler) i `najniza_cijena_u_poslj_30_dana` (bez točke). `jedinica_mjere` više nije pakiranje
  ("800g") nego oznaka "g (1kg)", "ml (1 L)", "bez (1 kom.)", "g (100 g)" - u zagradi je jedinica
  cijene po jedinici mjere. `neto_kolicina` je u kg ili L, i kod komadnih artikala ("bez", "kom",
  "komad", oko 60 % redaka) je to težina, ne broj komada - tamo pakiranje ostaje prazno.
  `sidrena_cijena` je tekst ("MPC na 2.5.2025: 1,99€"), ne broj. Akcija i dalje ostavlja MPC
  prazan. 17.11. VG ima 5614 šifri (16.11. 7013) - manje artikala u cjeniku, ne greška parsera.
  **Od 20.11.2026. opet novo zaglavlje:** stupci imaju nastavak `_robe` (`naziv_robe`,
  `sifra_robe` bez dijakritike, `marka_robe`, `maloprodajna_cijena_robe`,
  `cijena_za_jedinicin_mjere_robe`, `barkod_robe`), novi su `ean_barkod_robe` (isti kao
  `barkod_robe` u svim recima 20.11.) i `bazna_cijena_robe` (tekst "MPC na 2.5.2025: 1,99€",
  bivša `sidrena_cijena`). CSV je sad odvojen točka-zarezom, decimale su sa zarezom. Parser
  prihvaća stare i nove nazive.
  **Od 2.12.2026. novo ime datoteke** (zaglavlje i sadržaj isti kao 1.12.):
  `66089976432_Supermarket_240_Ulica kneza Ljudevita Posavskog_55_10410_Velika Gorica_cjenik robe_1_20261208_0715.csv`
  - Lidlov OIB naprijed, `_` umjesto razmaka iza "Supermarket", datum `YYYYMMDD`. Zadnji CSV
  starog imena je od 1.12. Skripta je do 7.12. tiho vukla taj CSV, a 8.12. je ispao iz prozora
  od 7 dana i `provjera` je pala (run 48135776483). `lidl_name_date` u `fetch.py` prihvaća oba
  oblika. CSV-ovi od 1.12. i 8.12. su UTF-8 s BOM-om, ne cp1250.
- Kategorije ima još samo Žabac (22 uže). Konzum i Lidl ih ne objavljuju od 17.11.2026., a
  Spar od 25.11. (do tada svi po 6 grubih).

## Stranica s akcijama (Sisak i Velika Gorica)

- **Akcija se ne prepoznaje usporedbom cijena.** Lidl ostavi MPC prazan kad je proizvod na
  akciji - akcijska cijena je tad jedina cijena u retku. Proizvod je na akciji kad je popunjen
  stupac akcijske cijene ili oznaka akcije (Plodine, Konzum, Spar, KTC), a za usporedbu služi
  najniža cijena u 30 dana ili, gdje je nema, bazna (sidrena) cijena.
- **KTC:** stranica po poslovnici (`/cjenici?poslovnica=RC SISAK PJ-41`), datum je u imenu CSV-a,
  za isti dan zna biti više objava. Poslovnica u Velikoj Gorici (PJ-8B) objavljuje samo datoteke
  sa samim zaglavljem (zadnja 2.10.), a druga (PJ-83) nijednu - zato se preskaču datoteke bez
  redaka, a KTC Velika Gorica u `fetch.py` ne diže uzbunu kad ne prođe (`"alarm": False`).
  18.11. PJ-8B prvi put ima artikle (1113); jedan dan još nije razlog za vraćanje uzbune. Kad nema
  akcije, KTC u stupac akcijske cijene upiše `0.00`; od 29.9. sisačke poslovnice nemaju nijednu akciju.
  **Od 27.11.2026. novi format** (zadnji stari CSV 26.11.; parser je pao tek u runovima 2.12. i
  3.12., drugi je srušio `provjera`). Ime je `95970838122_TRGOVINA-...-PJ73-roba-1-20261203-071002.csv`,
  a uz svaki dan ide i `-usluge-` datoteka (akontacije, 2 retka) koja nije cjenik - preskače se.
  Zaglavlje: naziv proizvoda, šifra robe, marka robe, neto količina, jedinica mjere,
  maloprodajna cijena, cijena za jedinicu mjere, barkod, EAN barkod, bazna cijena. Nema akcijske
  cijene, najniže u 30 dana ni kategorije. Akcija je tekst iza MPC-a (`0.69 Posebni oblik
  prodaje`), a MPC je tad akcijska cijena; bazna cijena = sidrena iz starog formata (isti
  artikl 26.11. i 3.12. 2,39). Cijene iznad 1000 imaju zarez tisućica (`1,099.00`), barkod je
  u apostrofima (`'3870547043238`). 3.12.: PJ-73 10868 artikala, 2003 na akciji; PJ-41 16516 i
  2411; PJ-8B 1113 i 65.
  **27.12.2026. ktc.hr odgovara iz Hrvatske, a izvana ne** (HTTP 522: Cloudflare ne dobije vezu s
  KTC-ovim serverom), pa ga ne može dohvatiti ni GitHub Actions. Zadnji run koji je prošao je od
  26.12. (16:55 UTC). Format cjenika je isti i parser nije uzrok. Nije poznato je li to kvar ili
  namjerna blokada stranog prometa. Kod 522 prvo usporediti dohvat s PC-a i iz inozemstva.
  **28.12. KTC opet prolazi** bez izmjene na našoj strani: oba runa (17:04 i 21:37 UTC) dohvatila su
  sve tri poslovnice s cjenikom od 28.12., a 29.12. ktc.hr odgovara sa svih 15 provjerenih lokacija
  izvan Hrvatske. Prekid je zahvatio sva tri runa 27.12.; uzrok nije poznat. Dohvat s PC-a nije
  uveden - razmotriti ga ako se prekid ponovi.
- **Eurospin:** jedan dnevni ZIP, ime je predvidivo (`cjenik_06.10.2026-7.30.zip`). Cijene i
  asortiman su istovjetni u svim prodavaonicama, pa se ista akcija spaja u jedan redak.
  **3.12.2026. eurospin.hr preusmjerava na eurospin.com** (2.12. stara adresa još radi). Stara
  putanja `/wp-content/themes/eurospin/documenti-prezzi/` vodi na 404. Popis je sad na
  `https://www.eurospin.com/hr-hr/cjenik/` (22 ZIP-a, 11.11.-2.12., isti naziv), linkovi na
  `/content/dam/eurospin/croatia/price-lists/`, ali 3.12. svi vraćaju 404 i u pregledniku -
  kvar je na Eurospinovoj strani. `fetch.py` gađa novu putanju, pa Eurospin proradi sam kad
  poprave. Uzbuna za oba Eurospina bila je utišana od 3.12. (Vatra); 8.12. oba prolaze s ZIP-om
  od 8.12., pa je uzbuna vraćena.
- **Plodine:** popis je na `/info-o-cijenama`; stara adresa `/cjenici` vraća 403 i s
  User-Agentom preglednika. Jedan dnevni ZIP sa svim prodavaonicama, šifra prodavaonice je treći
  element s kraja imena CSV-a. Cijene znaju biti pisane bez vodeće nule (`,75`).
  **Od 1.10.2026. novo zaglavlje:** nema stupaca akcijske cijene, neto količine, kategorije ni
  najniže cijene u 30 dana. Akcija je oznaka `poseban oblik prodaje` = `DA` (uz `naziv posebnog
  oblika prodaje` = "Akcija"), MPC je tad akcijska cijena, a za usporedbu je tu `sidrena cijena`
  (cijena na dan 2.5.2025.) - na stranici piše kao "cijena na dan 2. svibnja 2025.", ne precrtano.
  Provjereno 6.10. na 126 artikala koji su 30.9. bili bez akcije, a 6.10. na akciji: sidrena
  cijena je u medijanu jednaka redovnoj, za 108 od 126 unutar 5 %. Količina je u imenu
  ("VODA JAMNICA 1 L BOCA"), `jedinica mjere` je KOM ili KG (roba na vagu). CSV sad nabraja i
  artikle kojih u prodavaonici nema (`dostupno nedostupno` = `NEDOSTUPNO`, 6.10. 20157 od 37994
  redaka) - oni se preskaču. ZIP je narastao s ~64 MB na ~180 MB.
  **Od 24.11.2026.** `sidrena cijena` se zove `bazna cijena` - iste vrijednosti (25.11. jednaka
  sidrenoj iz ZIP-a od 22.11. na svih 38780 zajedničkih šifri; ZIP od 23.11. još ima staro
  ime). Parser prihvaća oba naziva. Cjenik od 25.11. ima i stupac `neto kolicina` ("1 L",
  "0,500 L"); parser ga ne koristi, pakiranje i dalje čita iz imena.
  **Od 18.12.2026. novo ime CSV-a u ZIP-u** (ime ZIP-a je isto):
  `92510683607_SUPERMARKET_ULICA_KNEZA_LJUDEVITA_POSAVSKOG_47_10410_VELIKA_GORICA_140_ROBA_582_20261218_0335.csv`
  - OIB naprijed, šifra prodavaonice je odmah ispred `ROBA`, a datum je `YYYYMMDD`. U zaglavlju je
  drugi redoslijed stupaca i novi `EAN barkod`; barkodovi su sad u njemu, a `Barkod` je prazan
  (24.12. kod svih dostupnih artikala u VG). Stranica s akcijama barkod ne koristi, pa ga parser i
  dalje čita iz `Barkod`. Skripta je do 23.12. tiho vukla cjenik od 17.12., a 24.12. je ispao iz
  prozora od 7 dana i `provjera` je pala (run 51638213817) - isti slijed kao Lidl 8.12. i Konzum
  15.12.
- **Žabac** nema stupac akcijske cijene jer je outlet - cijeli asortiman je sniženi. Zato na
  stranici ide sa svim artiklima i napomenom; sortiranje po popustu ga gura ispod pravih akcija.
