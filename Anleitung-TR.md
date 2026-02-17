# Kassenbuch Kullanim Kilavuzu (Turkce)

> **Doner / Imbiss isletmeleri icin detayli Kassenbuch rehberi**
> Bu kilavuz, Almanya'da gastronomi isletmesi isletenler icin Kassenbuch (Kasa Defteri) konusunu A'dan Z'ye aciklamaktadir.
> Almanca muhasebe terimleri orijinal halleriyle kullanilmis, aciklamalari Turkce yapilmistir.

---

**Icindekiler**

1. [Kassenbuch Nedir?](#1-kassenbuch-nedir)
2. [Yasal Zorunluluklar](#2-yasal-zorunluluklar)
3. [DATEV Kontenrahmen (SKR03)](#3-datev-kontenrahmen-skr03)
4. [Gunluk Akis](#4-gunluk-akis)
5. [Z-Raporu (Z-Bericht)](#5-z-raporu-z-bericht)
6. [Wechselgeld (Bozuk Para)](#6-wechselgeld-bozuk-para)
7. [Ubertrag (Devir)](#7-ubertrag-devir)
8. [Kartli Satislar](#8-kartli-satislar)
9. [Gutschein (Hediye Ceki)](#9-gutschein-hediye-ceki)
10. [Wareneinkauf (Nakit Alisveris)](#10-wareneinkauf-nakit-alisveris)
11. [Bankeinzahlung (Bankaya Yatirma)](#11-bankeinzahlung-bankaya-yatirma)
12. [KDV Ayrimi (%7 / %19)](#12-kdv-ayrimi-7--19)
13. [Sik Yapilan Hatalar](#13-sik-yapilan-hatalar)

---

## 1. Kassenbuch Nedir?

**Kassenbuch** (Kasa Defteri), isletmenizdeki tum **nakit** para hareketlerinin kayit altina alindigi yasal defterdir. Almanya'da **doppelte Buchfuhrung** (cift tarafli muhasebe) yapan her isletme Kassenbuch tutmak **zorundadir**.

### Neden onemli?

- Finanzamt (Maliye) her an denetim yapabilir
- Kassenbuch eksikse veya hatali ise **Hinzuschatzung** (tahmini vergi ekleme) yapilir -- yani Maliye sizin ne kazandiginizi tahmin eder ve genelde sizin aleyhinize olur
- Dogru tutulan bir Kassenbuch sizi vergiden kurtarmaz ama **gereksiz cezalardan** korur

### Kassenbuch'a Neler Yazilir?

| Islem Turu | Kassenbuch'a Girer mi? | Aciklama |
|---|:---:|---|
| Nakit satis (Barverkauf) | **EVET** | Z-Bericht'ten bar kisim |
| EC-Karte ile odeme | **HAYIR** | Nakit degil, banka islemine girer |
| Kreditkarte ile odeme | **HAYIR** | Nakit degil, banka islemine girer |
| Wechselgeld (bozuk para) koyma | **EVET** | Sabah kasaya para koyma |
| Wechselgeld cikarma | **EVET** | Aksam kasadan para cikarma |
| Bankaya nakit yatirma | **EVET** | Kasadan cikan para |
| Nakit alisveris (Wareneinkauf) | **EVET** | Kasadan odenen mal alimi |
| Maas odemeleri | **HAYIR** | Banka uzerinden yapilir |
| Kira odemeleri (Miete) | **HAYIR** | Banka uzerinden yapilir |
| Privatentnahme (sahibe nakit) | **EVET** | Kasadan kisisel para cekme |
| Gutschein satisi | **EVET** | Nakit alinan hediye ceki |

> **Altin Kural:** Kassenbuch'a **SADECE nakit islemler** yazilir. Eger para fiziksel olarak kasaya girdiyse veya kasadan ciktiysa, yazilir. Diger her sey (banka havale, EC-Karte, online odeme) Kassenbuch'a **YAZILMAZ**.

---

## 2. Yasal Zorunluluklar

Almanya'da Kassenbuch tutarken uymak zorunda oldugunuz yasal kurallar vardir. Bunlar **GoBD** (Grundsatze zur ordnungsmasigen Fuhrung und Aufbewahrung von Buchern, Aufzeichnungen und Unterlagen in elektronischer Form sowie zum Datenzugriff) kurallarindan gelir.

### GoBD'nin 4 Temel Kurali

| Kural (Almanca) | Turkce Aciklama | Ne Demek? |
|---|---|---|
| **Zeitnah** | Zamaninda kayit | Buchung'lari **ayni gun** yapmaniz gerekir. "Haftaya yaparim" olmaz! |
| **Luckenlos** | Kesintisiz | Hic bir gun atlanmaz, hic bir Buchung silinmez. Arada bosluk olmamali. |
| **Unveranderbar** | Degistirilemez | Bir kez yazilan kayit degistirilemez. Hata varsa **Storno** (iptal) kaydi girilir. Silmek/uzerine yazmak **YASAK**. |
| **Einzelaufzeichnungspflicht** | Tek tek kayit zorunlulugu | Her islem ayri ayri kayit altina alinir. "Toplam 500 EUR satis" olmaz, gun gun yazilir. |

### Kassenminusverbot (Kasa Eksi Yasagi)

> **UYARI: Kasada eksi bakiye olamaz!**
>
> Kassenminusverbot, kasanizin bakiyesinin hicbir zaman sifirin altina dusmemesi gerektigini soyler. Dusunun: fiziksel kasanizda -50 EUR olamaz, degil mi? Kasada para yoksa para cikamazsiniz.
>
> Eger sisteminizde eksi bakiye goruyorsaniz, bir hata var demektir:
> - Wechselgeld kaydi unutulmus olabilir
> - Bir Buchung yanlis sirayla girilmis olabilir
> - Bir gelir kaydi eksik olabilir
>
> **Finanzamt eksi bakiye gordugunde, defterleri tamamen reddedebilir!**

### TSE Zorunlulugu (Technische Sicherheitseinrichtung)

2020'den itibaren Almanya'da tum yazar kasalarda **TSE** (Teknische Sicherheitseinrichtung) bulunmasi zorunludur. Bu, dijital bir guvenlik modulu olup her fisi dijital olarak imzalar ve degistirilemez hale getirir.

- Her yazar kasada TSE-Modul olmali
- Fissiz satis **yasak**
- Finanzamt TSE verilerini kontrol edebilir

### Saklama Suresi

**Aufbewahrungspflicht** (Saklama Zorunlulugu) geregi:

- **10 yil** - Tum Kassenbuch kayitlari, Z-Berichte, fisler (§147 AO)
- Bu sure, ilgili takvim yilinin sonundan itibaren baslar
- Ornek: 2025 kayitlari --> 31.12.2035'e kadar saklanmali

> **Onemli:** Termal fislerin yazisi zamanla soluyor! Fotokopisi veya dijital taramasi alinmalidir.

---

## 3. DATEV Kontenrahmen (SKR03)

DATEV, Almanya'da en yaygin kullanilan muhasebe yazilimi sistemidir. **SKR03** (Standardkontenrahmen 03) ise en cok kullanilan hesap planidir. Asagidaki hesaplari (Konto) bilmeniz yeterlidir.

### Temel Hesaplar (Konten)

| Konto | Almanca Adi | Turkce Aciklama | Ne Zaman Kullanilir? |
|:---:|---|---|---|
| **1000** | Kasse | Kasa | Her Kassenbuch isleminin bir tarafi |
| **1200** | Bank | Banka | Bankaya para yatirma/cekme |
| **1360** | Geldtransit | Para Gecisi | Bankaya yatirmada ara hesap |
| **1590** | Durchlaufende Posten | Gecici Kalemler | Gutschein (hediye ceki) islemleri |
| **1800** | Privatentnahme | Sahip Para Cekme | Kasadan kisisel para alma |
| **1890** | Privateinlage | Sahip Para Koyma | Kasaya kisisel para koyma (Wechselgeld) |
| **3300** | Wareneingang 7% | Mal Alimi %7 KDV | Nakit gida alimi (doner eti, ekmek vb.) |
| **3400** | Wareneingang 19% | Mal Alimi %19 KDV | Nakit icecek, malzeme alimi |
| **4930** | Burobedarf | Ofis Malzemesi | Nakit alinan ofis malzemeleri |
| **4980** | Sonstige Kosten | Diger Giderler | Siniflandirilmayan diger nakit giderler |
| **8100** | Erlose 7% USt | Gelirler %7 KDV | Paket satis (Ausser Haus) |
| **8300** | Erlose 19% USt | Gelirler %19 KDV | Icecek satisi, yerinde yeme (Im Haus) |

### KDV (Umsatzsteuer) Oranlari

| Oran | Almanca | Ne Icin? | Ornekler |
|:---:|---|---|---|
| **%7** | Ermassigter Steuersatz | Paket yemek (Ausser Haus) | Doner paket, Pizza paket, Durum paket |
| **%19** | Regelsteuersatz | Icecekler + Yerinde yeme (Im Haus) | Cola, Ayran, Bier, yerinde yeme |
| **%0** | Steuerfrei | Gutschein (hediye ceki) | Mehrzweckgutschein satisi |

> **Dikkat:** Ayni urun paket mi yoksa yerinde mi yenildigine gore farkli KDV orani uygulenir! Doner paket = %7, Doner yerinde = %19. Bu ayrimi Z-Bericht otomatik yapar.

---

## 4. Gunluk Akis

Bir doner/imbiss isletmesinde gunluk Kassenbuch akisi su sekildedir:

### Sabah Acilis

```
07:00 - Dukkan acilir
       - Kasaya Wechselgeld (bozuk para) konur: ornegin 100,00 EUR
       - Bu bir Privateinlage (1890) olarak kaydedilir
       - Buchungssatz: 1000 Kasse AN 1890 Privateinlage = 100,00 EUR
```

### Gun Ici

```
07:00 - 22:00 arasi
       - Musterilere satis yapilir
       - Nakit satislar kasaya girer
       - EC-Karte odemeleri bankaya gider (Kassenbuch'a yazilmaz!)
       - Nakit alisveris yapilirsa fis alinir ve kaydedilir
```

### Aksam Kapanis

```
22:00 - Dukkan kapanir
       1. Z-Bericht kesilir (yazar kasadan)
       2. Z-Bericht'ten BAR satislar kaydedilir:
          - %7 satislar --> 1000 Kasse AN 8100 Erlose 7%
          - %19 satislar --> 1000 Kasse AN 8300 Erlose 19%
          - Gutschein varsa --> 1000 Kasse AN 1590 Durchl. Posten
       3. Nakit alisverisler kaydedilir (fisileriyle)
       4. Wechselgeld kasadan cikarilir:
          - Buchungssatz: 1800 Privatentnahme AN 1000 Kasse = 100,00 EUR
       5. Kasadaki para sayilir
       6. Sayilan para = Kassenbuch bakiyesi olmali (Kassenbestand)
       7. Uyusmuyorsa --> Kassendifferenz (kasa farki) arastirilir
```

### Ornek Gunluk Akis Tablosu

| Saat | Islem | Einnahme (Giris) | Ausgabe (Cikis) | Bakiye |
|---|---|---:|---:|---:|
| 07:00 | Ubertrag (onceki gunden devir) | | | 0,00 EUR |
| 07:00 | Wechselgeld koyma (Privateinlage) | 100,00 EUR | | 100,00 EUR |
| 22:00 | Z-Bericht Bar 7% (Erlose) | 310,00 EUR | | 410,00 EUR |
| 22:00 | Z-Bericht Bar 19% (Erlose) | 90,00 EUR | | 500,00 EUR |
| 22:00 | Gutschein satisi | 20,00 EUR | | 520,00 EUR |
| 22:00 | Wechselgeld cikarma (Privatentnahme) | | 100,00 EUR | 420,00 EUR |
| | **Kassenbestand (Kasa Bakiyesi)** | | | **420,00 EUR** |

---

## 5. Z-Raporu (Z-Bericht)

**Z-Bericht** (Z-Raporu), yazar kasanin gun sonunda cikardigi **sifirlamali** rapora denir. "Z" harfi **Zahl** (rakam) veya Almanca'da sifirlamayi temsil eder. Z-Bericht kesildiginde yazar kasanin gun sonu sayaci sifirlanir.

### Z-Bericht'te Ne Yazar?

| Z-Bericht Alani | Kassenbuch'a Girer mi? | Aciklama |
|---|:---:|---|
| Bruttoumsatz (Toplam Ciro) | **HAYIR** | Sadece bilgi amacli, dogrudan yazilmaz |
| Nettoumsatz (Net Ciro) | **HAYIR** | Bilgi amacli |
| Bar (Nakit) | **EVET** | Sadece bu kisim Kassenbuch'a girer! |
| EC-Karte | **HAYIR** | Banka uzerinden takip edilir |
| Kreditkarte | **HAYIR** | Banka uzerinden takip edilir |
| Bar 7% (Nakit %7 KDV) | **EVET** | 1000 an 8100 olarak yazilir |
| Bar 19% (Nakit %19 KDV) | **EVET** | 1000 an 8300 olarak yazilir |
| Gutschein (Hediye Ceki) | **EVET** | 1000 an 1590 olarak yazilir |
| Retoure/Storno (Iade) | **EVET** | Eksi Buchung olarak yazilir |

### Ornek Z-Bericht ve Buchung'lar

Diyelim ki Z-Bericht'iniz su sekilde:

```
========================================
         Z-BERICHT / Z-RAPORU
         Tarih: 15.03.2025
         Z-Nr: 0847
========================================
Bruttoumsatz:          580,00 EUR
----------------------------------------
Zahlungsarten (Odeme Turleri):
  Bar (Nakit):         420,00 EUR
  EC-Karte:            160,00 EUR
----------------------------------------
Bar nach Steuersatz (Nakit KDV'ye gore):
  Bar 7% (Paket):     310,00 EUR
  Bar 19% (Icecek+):   90,00 EUR
  Gutschein:            20,00 EUR
========================================
```

Bu Z-Bericht'ten su **3 Buchung** yapilir:

**Buchung 1 - Paket Satislar (%7 KDV):**
```
1000 Kasse    AN    8100 Erlose 7%    =    310,00 EUR
Aciklama: Z-Nr 0847, Bar 7%, Paket satislar
```

**Buchung 2 - Icecek ve Yerinde Satislar (%19 KDV):**
```
1000 Kasse    AN    8300 Erlose 19%   =     90,00 EUR
Aciklama: Z-Nr 0847, Bar 19%, Icecek/Im Haus
```

**Buchung 3 - Gutschein Satisi (%0 KDV):**
```
1000 Kasse    AN    1590 Durchl. Posten =   20,00 EUR
Aciklama: Z-Nr 0847, Gutschein satisi
```

> **Kontrol:** 310 + 90 + 20 = 420 EUR. Bu, Z-Bericht'teki **Bar (Nakit)** toplami ile ayni olmali! EC-Karte'nin 160 EUR'su Kassenbuch'a **YAZILMAZ**.

> **Onemli:** Z-Bericht'i kestikten sonra **mutlaka saklayin**. Ister ciktiyi dosyalayin, ister fotorafini cekin, ister dijital olarak kaydedin. Z-Bericht olmadan yapilan kayitlar gecersizdir. 10 yil saklama zorunlulugu var!

---

## 6. Wechselgeld (Bozuk Para)

**Wechselgeld**, gun basinda kasaya koydugunuz bozuk para ve kucuk banknotlardir. Musteriye para ustu verebilmeniz icin kasada hazir bulunmasi gereken paradir.

### Neden Onemli?

- Kasada her gun ayni miktarda Wechselgeld olmali (ornegin 100 EUR)
- Sabah koyulur, aksam cikarilir
- Dogru kaydedilmezse kasa bakiyesi her gun 100 EUR fazla gorunur ve Finanzamt bunu **gizli gelir** olarak yorumlayabilir!

### Yontem 1: Privateinlage / Privatentnahme (Onerilen)

Bu en basit ve en yaygin yontemdir. Wechselgeld, isletme sahibinin kisisel parasindan kasaya konmus gibi kaydedilir.

**Sabah - Kasaya Koyma:**
```
1000 Kasse    AN    1890 Privateinlage    =    100,00 EUR
Aciklama: Wechselgeld Einlage (bozuk para koyma)
```

**Aksam - Kasadan Cikarma:**
```
1800 Privatentnahme    AN    1000 Kasse   =    100,00 EUR
Aciklama: Wechselgeld Entnahme (bozuk para cikarma)
```

> **Dikkat:** Wechselgeld miktari her gun **ayni** olmali. Sabah 100 EUR koydunuz, aksam 100 EUR cikarin. Eger farkli miktarlar koyup cikariyorsaniz, Finanzamt bunu sorgulamaya baslar.

### Yontem 2: Geldtransit / Tresor (Buyuk Isletmeler)

Eger isletmenizde bir **Tresor** (kasa) varsa ve Wechselgeld oradan aliniyorsa:

**Sabah - Tresor'dan Kasaya:**
```
1000 Kasse    AN    1360 Geldtransit     =    100,00 EUR
Aciklama: Wechselgeld aus Tresor
```

**Aksam - Kasadan Tresor'a:**
```
1360 Geldtransit    AN    1000 Kasse     =    100,00 EUR
Aciklama: Wechselgeld in Tresor
```

### Siralama Uyarisi

> **KRITIK: Buchung siralama cok onemli!**
>
> Wechselgeld koyma islemi **mutlaka** Z-Bericht kayitlarindan **ONCE** yapilmali.
> Wechselgeld cikarma islemi **mutlaka** Z-Bericht kayitlarindan **SONRA** yapilmali.
>
> Yanlis siralama --> Kassenminusverbot ihlali (eksi bakiye) riski!
>
> **Dogru siralama:**
> 1. Wechselgeld Einlage (koyma)
> 2. Z-Bericht Buchung'lari (satislar)
> 3. Wareneinkauf (nakit alisveris varsa)
> 4. Bankeinzahlung (bankaya yatirma varsa)
> 5. Wechselgeld Entnahme (cikarma)

---

## 7. Ubertrag (Devir)

**Ubertrag** (Devir), bir gunun kasa bakiyesinin (Kassenbestand) bir sonraki gune aktarilmasi demektir. Bu, Kassenbuch'un **zincir prensibi** (Kettenprinzip) geregi zorunludur.

### Temel Kural

```
Gunun son bakiyesi = Ertesi gunun ilk bakiyesi
```

Bu zincir **ASLA** kirilamaz. Her gun, onceki gunun bakiyesiyle baslar.

### 3 Gunluk Ornek

**1. Gun - Pazartesi (15.03.2025)**

| Islem | Einnahme | Ausgabe | Bakiye |
|---|---:|---:|---:|
| Ubertrag (onceki gun) | | | 0,00 EUR |
| Wechselgeld Einlage | 100,00 | | 100,00 |
| Z-Bericht Bar 7% | 280,00 | | 380,00 |
| Z-Bericht Bar 19% | 85,00 | | 465,00 |
| Wechselgeld Entnahme | | 100,00 | 365,00 |
| **Kassenbestand** | | | **365,00 EUR** |

**2. Gun - Sali (16.03.2025)**

| Islem | Einnahme | Ausgabe | Bakiye |
|---|---:|---:|---:|
| **Ubertrag** | | | **365,00 EUR** |
| Wechselgeld Einlage | 100,00 | | 465,00 |
| Z-Bericht Bar 7% | 350,00 | | 815,00 |
| Z-Bericht Bar 19% | 95,00 | | 910,00 |
| Wareneinkauf (%7) | | 45,00 | 865,00 |
| Bankeinzahlung | | 500,00 | 365,00 |
| Wechselgeld Entnahme | | 100,00 | 265,00 |
| **Kassenbestand** | | | **265,00 EUR** |

**3. Gun - Carsamba (17.03.2025)**

| Islem | Einnahme | Ausgabe | Bakiye |
|---|---:|---:|---:|
| **Ubertrag** | | | **265,00 EUR** |
| Wechselgeld Einlage | 100,00 | | 365,00 |
| Z-Bericht Bar 7% | 290,00 | | 655,00 |
| Z-Bericht Bar 19% | 78,00 | | 733,00 |
| Wechselgeld Entnahme | | 100,00 | 633,00 |
| **Kassenbestand** | | | **633,00 EUR** |

> **Dikkat:** Pazartesi 365 EUR --> Sali 365 EUR ile basladi. Sali 265 EUR --> Carsamba 265 EUR ile basladi. Zincir **hicbir zaman** kirilmaz!

> **Kapali Gunler:** Eger Pazar gunleri kapaliysiniz, Cumartesi'nin bakiyesi Pazartesi'ye devir eder. Arada kayit olmasa bile bakiye degismez.

---

## 8. Kartli Satislar

### EC-Karte ve Kreditkarte Islemleri

**Temel Kural: Kartli odemeler Kassenbuch'a YAZILMAZ!**

Neden? Cunku kartli odemeler nakit degildir. Para, odeme terminali uzerinden dogrudan bankaniza gider. Bu islemler **Bankbuch** (Banka Defteri) veya banka hesap hareketlerinizde gorulur.

### Z-Bericht'ten Ayristirma

Z-Bericht'te toplam ciroya (Bruttoumsatz) **hem nakit hem kartli** satislar dahildir. Kassenbuch'a yazarken sadece **Bar** (Nakit) kismini alirsiniz.

```
Z-Bericht Ornegi:
  Bruttoumsatz:    580,00 EUR   <-- Toplam (Kassenbuch'a YAZILMAZ)
  Bar (Nakit):     420,00 EUR   <-- SADECE BU KISIM Kassenbuch'a yazilir
  EC-Karte:        160,00 EUR   <-- Kassenbuch'a YAZILMAZ
```

### Sik Yapilan Hata

> **YANLIS:** Z-Bericht'teki toplam ciroyu (580 EUR) Kassenbuch'a yazmak
>
> **DOGRU:** Sadece Bar (420 EUR) kismini yazmak (KDV'ye gore ayristirarak: 7% ve 19%)

Eger yanlislikla toplam ciroyu yazarsaniz:
- Kasa bakiyeniz gercekte kasada olan paradan **fazla** gorunur
- Kasayi saydiginizda fark cikar (**Kassendifferenz**)
- Finanzamt bu farki inceler

---

## 9. Gutschein (Hediye Ceki)

**Gutschein** (Hediye Ceki), musterilerinize sattiginiz veya hediye ettiginiz, daha sonra kullanimlari icin gecerli olan deger kuponlaridir.

### Neden %0 KDV?

Gutschein satin alindiginda **henuz bir mal veya hizmet teslim edilmemistir**. Bu nedenle KDV dogurmaz. KDV, Gutschein **kullanildiginda** (eingelost) uygulanir.

### Kassenbuch'ta Gutschein Kaydi

**Gutschein Satisi (musteri satin aldiginda):**
```
1000 Kasse    AN    1590 Durchlaufende Posten    =    25,00 EUR
Aciklama: Gutschein satisi, Gutschein-Nr: 0042
```

**Gutschein Kullanimi (musteri kullandiginda):**
Gutschein kullanildiginda nakit kasaya girmez, dolayisiyla Kassenbuch'ta ayri bir Buchung **yapilmaz**. Ama Z-Bericht'te gorunur. Sadece Z-Bericht'teki **Bar** (nakit) kismi zaten Gutschein'i icermez, cunku Gutschein ile odeme nakit odeme degildir.

> **Dikkat:** Gutschein ile yapilan odeme Kassenbuch'a **YAZILMAZ**. Sadece Gutschein'in **satisi** nakit alindiysa yazilir.

### Mehrzweckgutschein vs Einzweckgutschein

01.01.2019 tarihinden itibaren iki tur Gutschein vardir:

| Tur | Almanca | Aciklama | KDV |
|---|---|---|---|
| **Mehrzweckgutschein** | Cok amacli hediye ceki | Birden fazla urun/hizmet icin kullanilabilir (ornegin genel doner hediye ceki) | Satista %0, kullanildiginda ilgili oran |
| **Einzweckgutschein** | Tek amacli hediye ceki | Sadece belirli bir urun icin (ornegin "1 Doner Teller") | Satista KDV dogar cunku urun belli |

> **Pratikte:** Cogu doner isletmesinde Gutschein'ler **Mehrzweckgutschein** olarak islenir cunku musterinin ne alacagi onceden belli degildir. Bu durumda satista %0 KDV uygulanir ve 1590 hesabina yazilir.

---

## 10. Wareneinkauf (Nakit Alisveris)

Eger isletme icin gereken malzemeleri (et, ekmek, icecek, temizlik malzemesi vb.) **nakit** olarak satin aliyorsaniz, bu Kassenbuch'a yazilmalidir.

### Temel Kural

- Nakit alisveris = Kassenbuch'a **YAZILIR**
- Fatura/fis **ZORUNLUDUR** (Belegpflicht: Belgesiz Buchung olmaz!)
- KDV oranina gore dogru hesaba yazilir

### KDV'ye Gore Hesaplar

| Mal Turu | KDV | Konto | Ornek |
|---|:---:|:---:|---|
| Gida (yiyecek) | %7 | **3300** | Doner eti, ekmek, salata, patates |
| Icecek | %19 | **3400** | Cola, Ayran, su, meyve suyu |
| Ofis malzemesi | %19 | **4930** | Kalem, kagit, toner |
| Diger | %19 | **4980** | Temizlik malz., kucuk alet |

### Ornek Buchung'lar

**Metro'dan nakit et alimi (fis var):**
```
3300 Wareneingang 7%    AN    1000 Kasse    =    85,00 EUR
Aciklama: Wareneinkauf Metro, Beleg-Nr: 4521, Doner eti
```

**Getrankehandler'den nakit icecek alimi:**
```
3400 Wareneingang 19%   AN    1000 Kasse    =    62,00 EUR
Aciklama: Wareneinkauf Getranke, Beleg-Nr: 789, Cola/Ayran
```

### Karisik Fisler

Bazen bir fiste hem %7 hem %19 urunler olabilir (ornegin Metro'dan hem et hem icecek aldiniz). Bu durumda:

**Yontem: Fisi KDV'ye gore ayirin ve 2 ayri Buchung yapin**

```
Fis toplami: 147,00 EUR
  - Gida (%7):    85,00 EUR
  - Icecek (%19): 62,00 EUR

Buchung 1: 3300 Wareneingang 7%  AN 1000 Kasse = 85,00 EUR
Buchung 2: 3400 Wareneingang 19% AN 1000 Kasse = 62,00 EUR
```

> **Belge Zorunlulugu:** Her nakit alisveris icin fis veya fatura alin! Finanzamt belgesiz harcama kabul etmez. "Fis almadim" gecerli bir mazeret degildir. Fisi kaybettiyseniz **Eigenbeleg** (kendi belgeniz) duzenlemeniz gerekir, ama bu sadece istisnai durumlarda kabul edilir.

---

## 11. Bankeinzahlung (Bankaya Yatirma)

Kasadaki nakit parayi bankaya yatirmak istediginizde, bu islem **Geldtransit** (para gecisi) hesabi uzerinden kaydedilir.

### Neden Geldtransit?

Para kasadan cikar ama bankaya henuz gecmemis olabilir (ornegin gece kasasindan yatirdiniz, banka ertesi gun isledi). **1360 Geldtransit** hesabi bu aradaki gecis suresi icin kullanilir.

### Buchungssatz

**Kassenbuch tarafinda (kasadan cikis):**
```
1360 Geldtransit    AN    1000 Kasse    =    500,00 EUR
Aciklama: Bankeinzahlung, Bareinzahlung auf Geschaeftskonto
```

**Banka tarafinda (bankaya giris) -- Bu Kassenbuch'a YAZILMAZ:**
```
1200 Bank    AN    1360 Geldtransit    =    500,00 EUR
(Bu kayit banka hesap hareketlerinde yapilir)
```

### Bakiye Kontrolu

> **UYARI: Bankeinzahlung yapmadan once kasada yeterli para oldugundan emin olun!**
>
> Ornek: Kasada 420 EUR var. 500 EUR yatiramzsiniz cunku bakiye eksiye duser!
>
> **Dogru siralama:**
> 1. Once Z-Bericht'i kaydedin (kasaya para girisi)
> 2. Sonra Bankeinzahlung yapin (kasadan para cikisi)
> 3. Kalan bakiyenin sifir veya ustuunde oldugundan emin olun

### Ornek Senaryo

```
Kasa bakiyesi:           520,00 EUR
Bankeinzahlung:         -500,00 EUR
Kalan bakiye:             20,00 EUR  ✓ (Pozitif - sorun yok)

Kasa bakiyesi:           420,00 EUR
Bankeinzahlung:         -500,00 EUR
Kalan bakiye:            -80,00 EUR  ✗ (EKSI - Kassenminusverbot ihlali!)
```

---

## 12. KDV Ayrimi (%7 / %19)

Almanya'da gastronomi sektorunde KDV ayrimi ozellikle onemlidir. Ayni urunun **paket** (Ausser Haus) ve **yerinde** (Im Haus) satisi farkli KDV oranlarina tabidir.

### Temel Kural

| Satis Sekli | KDV Orani | Almanca | Konto |
|---|:---:|---|:---:|
| Paket satis (Ausser Haus) | **%7** | Ermassigter Steuersatz | 8100 |
| Yerinde yeme (Im Haus) | **%19** | Regelsteuersatz | 8300 |
| Icecekler (her zaman) | **%19** | Regelsteuersatz | 8300 |

> **Onemli:** Icecekler ister paket ister yerinde olsun **HER ZAMAN %19 KDV** uygulanir! Sadece yiyeceklerde paket/yerinde farki vardir.

### Urun Bazinda KDV Tablosu

| Urun | Paket (%7) | Yerinde (%19) | Notlar |
|---|:---:|:---:|---|
| Doner Kebab | %7 | %19 | En cok satilan urun |
| Durum | %7 | %19 | |
| Lahmacun | %7 | %19 | |
| Pizza | %7 | %19 | |
| Doner Teller (Tabak) | %7 | %19 | Genelde yerinde yenir |
| Pommes Frites | %7 | %19 | |
| Salat | %7 | %19 | |
| Falafel | %7 | %19 | |
| Pide | %7 | %19 | |
| Borek | %7 | %19 | |
| **Cola / Fanta / Sprite** | **%19** | **%19** | Icecek -- her zaman %19! |
| **Ayran** | **%19** | **%19** | Icecek -- her zaman %19! |
| **Wasser (Su)** | **%19** | **%19** | Icecek -- her zaman %19! |
| **Bier (Bira)** | **%19** | **%19** | Icecek -- her zaman %19! |
| **Saft (Meyve Suyu)** | **%19** | **%19** | Icecek -- her zaman %19! |
| **Tee / Kaffee (Cay/Kahve)** | **%19** | **%19** | Icecek -- her zaman %19! |

### BU-Schlussel (Buchungsschlussel)

Muhasebe programlarinda KDV'yi dogru islemek icin kullanilan kodlardir:

| BU-Schlussel | Anlami | Ne Zaman Kullanilir? |
|:---:|---|---|
| **2** | Umsatzsteuer %7 (Satista %7 KDV) | Satis: 1000 Kasse an 8100 Erlose 7% |
| **3** | Umsatzsteuer %19 (Satista %19 KDV) | Satis: 1000 Kasse an 8300 Erlose 19% |
| **8** | Vorsteuer %7 (Alimda %7 KDV) | Alim: 3300 Wareneingang 7% an 1000 Kasse |
| **9** | Vorsteuer %19 (Alimda %19 KDV) | Alim: 3400 Wareneingang 19% an 1000 Kasse |
| **40** | Ohne Steuer (KDV'siz) | Gutschein, Privateinlage, Geldtransit vb. |

### Ornek: Bir Gunun KDV Ayrimi

```
Z-Bericht Nakit (Bar) Detayi:
  Bar 7%:   310,00 EUR   (Paket yemekler: doner, durum, pizza vb.)
  Bar 19%:   90,00 EUR   (Icecekler + yerinde yiyenler)

Buchung 1:
  1000 Kasse AN 8100 Erlose 7% = 310,00 EUR (BU-Schlussel: 2)

Buchung 2:
  1000 Kasse AN 8300 Erlose 19% = 90,00 EUR (BU-Schlussel: 3)
```

---

## 13. Sik Yapilan Hatalar

Asagida doner/imbiss isletmecilerinin Kassenbuch tutarken en cok yaptiklari hatalar ve dogru yaklasimlari listelenmistir.

### Hata 1: EC-Karte Satislarini Kassenbuch'a Yazmak

| | Aciklama |
|---|---|
| **YANLIS** | Z-Bericht toplam cirosunu (Bar + EC) Kassenbuch'a yazmak |
| **DOGRU** | Sadece **Bar** (nakit) kismini yazmak. EC-Karte kasaya nakit girmez! |

### Hata 2: Wechselgeld Kaydini Unutmak

| | Aciklama |
|---|---|
| **YANLIS** | Her gun kasaya 100 EUR Wechselgeld koyup kayit yapmamak |
| **DOGRU** | Sabah Privateinlage (1890), aksam Privatentnahme (1800) kaydi yapmak |
| **Sonuc** | Kayit yapilmazsa kasa bakiyesi her gun 100 EUR fazla gorunur ve aciklanamaz |

### Hata 3: Kasa Bakiyesinin Eksiye Dusmesi (Kassenminusverbot)

| | Aciklama |
|---|---|
| **YANLIS** | Once Bankeinzahlung yazip sonra Z-Bericht'i kaydetmek |
| **DOGRU** | Once gelir kayitlari, sonra gider kayitlari. Siralama cok onemli! |
| **Sonuc** | Eksi bakiye Finanzamt'in defteri tamamen reddetmesine neden olabilir |

### Hata 4: KDV Oranlarini Karistirmak

| | Aciklama |
|---|---|
| **YANLIS** | Tum satislari tek bir KDV oraninda (%19) kaydetmek |
| **DOGRU** | Z-Bericht'teki %7 ve %19 ayrimina gore ayri ayri kaydetmek |
| **Sonuc** | Yanlis KDV beyani --> Vergi cezasi |

### Hata 5: Z-Bericht Kesmemek veya Kaybetmek

| | Aciklama |
|---|---|
| **YANLIS** | Z-Bericht kesmeden gunluk satis tahmin etmek |
| **DOGRU** | Her gun kapanista Z-Bericht kesmek ve **10 yil saklamak** |
| **Sonuc** | Belgesiz Buchung gecersizdir. Finanzamt Hinzuschatzung yapar |

### Hata 6: Buchung'lari Gec Kaydetmek

| | Aciklama |
|---|---|
| **YANLIS** | "Ay sonunda topluca girerim" demek |
| **DOGRU** | **Zeitnah** kurali geregi her gun ayni gun kaydetmek |
| **Sonuc** | GoBD ihlali, defterler reddedilebilir |

### Hata 7: Ubertrag (Devir) Zincirini Kirmak

| | Aciklama |
|---|---|
| **YANLIS** | Her gune 0 EUR ile baslamak veya devir bakiyesini degistirmek |
| **DOGRU** | Onceki gunun son bakiyesi = bugunku ilk bakiye. Zincir kirilmaz! |
| **Sonuc** | Luckenlos kurali ihlali |

### Hata 8: Gutschein'e KDV Uygulamak

| | Aciklama |
|---|---|
| **YANLIS** | Gutschein satisini %7 veya %19 ile kaydetmek |
| **DOGRU** | Mehrzweckgutschein satista %0 KDV, Konto 1590 Durchlaufende Posten |
| **Sonuc** | Yanlis KDV hesaplamasi, fazla veya eksik vergi odemesi |

### Hata 9: Nakit Alisveriste Fis Almamak

| | Aciklama |
|---|---|
| **YANLIS** | Metro'dan alisveris yapip fissiz kayit girmek |
| **DOGRU** | **Belegpflicht:** Her Buchung icin bir belge olmali. "Keine Buchung ohne Beleg!" |
| **Sonuc** | Belgesiz giderler kabul edilmez, vergi matrahini dusuremezsiniz |

### Hata 10: Kassenbuch'u Elle Degistirmek (Radieren/Uberschreiben)

| | Aciklama |
|---|---|
| **YANLIS** | Kagit Kassenbuch'ta silgi ile silmek veya uzerine yazmak |
| **DOGRU** | Hata varsa **Storno-Buchung** (iptal kaydi) girerek duzeltmek |
| **Sonuc** | **Unveranderbar** kurali ihlali. Degistirilmis defterler gecersizdir |

### Hata 11: Privatentnahme Kaydi Yapmamak

| | Aciklama |
|---|---|
| **YANLIS** | Kasadan kendi ihtiyaciniz icin 50 EUR alip kayit yapmamak |
| **DOGRU** | 1800 Privatentnahme an 1000 Kasse = 50 EUR kaydi yapmak |
| **Sonuc** | Kasa bakiyesi ile fiziksel kasa uyusmaz, Kassendifferenz olusur |

### Hata 12: Icecekleri %7 KDV ile Kaydetmek

| | Aciklama |
|---|---|
| **YANLIS** | "Musteriye paket verdim" diye Cola'yi %7 ile kaydetmek |
| **DOGRU** | Icecekler paket olsun yerinde olsun **HER ZAMAN %19 KDV** |
| **Sonuc** | Vergi farki icin ceza + faiz |

---

## Ozet: En Onemli Kurallar

1. **Sadece nakit** islemler Kassenbuch'a yazilir
2. **Her gun** Z-Bericht kesin ve kaydedin
3. **Wechselgeld** sabah koyun, aksam cikarin -- ikisini de kaydedin
4. **KDV ayrimini** dogru yapin: %7 paket yemek, %19 icecek ve yerinde yeme
5. **Ubertrag** zincirini kirmayin: dunku son bakiye = bugunun ilk bakiyesi
6. **Kassenminusverbot**: Kasa bakiyesi asla eksiye dusmez
7. **Belge zorunlu**: Keine Buchung ohne Beleg!
8. **10 yil** saklayin: Z-Berichte, fisler, Kassenbuch kayitlari
9. **Zeitnah** kaydedin: ayni gun, her gun
10. Hata yaptiysaniz **silmeyin**, Storno-Buchung girin

---

> **Bu kilavuz, genel bilgilendirme amaclidir ve profesyonel vergi danismanliginin (Steuerberatung) yerini tutmaz. Isletmenize ozel konularda mutlaka Steuerberater'inize (Mali Musavirinize) danisin.**

---

*Kassenbuch KMP App -- Kullanim Kilavuzu (Turkce)*
*Son guncelleme: Subat 2026*
