# 20 Manuel Türkçe Tahmin

Aşağıdaki sonuçlar kayıtlı model ve `aggregation_strategy="simple"` kullanılarak üretilmiştir. `—`, modelin herhangi bir varlık bulmadığını gösterir. Skorlar iki ondalığa yuvarlanmıştır.

| No | Türkçe cümle | Model tahmini |
|---:|---|---|
| 1 | Yağmur bugün İstanbul'a gitti. | Yağmur → PER (0,53); İstanbul → LOC (1,00) |
| 2 | Deniz Ankara'da yeni bir işe başladı. | Ankara → LOC (1,00) |
| 3 | Umut Microsoft ile görüşme yaptı. | Microsoft → ORG (0,97) |
| 4 | Paris bugün arkadaşlarıyla sinemaya gitti. | Paris → LOC (1,00) |
| 5 | Jordan İstanbul'daki etkinliğe katıldı. | `Jor` → ORG (0,59); `##dan` → PER (0,53); İstanbul → LOC (0,95) |
| 6 | Ford bugün Bursa'yı ziyaret etti. | Bursa → LOC (1,00) |
| 7 | Amazon oldukça uzun bir nehirdir. | Amazon → LOC (1,00) |
| 8 | Apple bu sabah çok güzel görünüyordu. | Apple → ORG (0,99) |
| 9 | Van kedileri dünyaca ünlüdür. | Van kedileri → LOC (0,95) |
| 10 | Batman Türkiye'nin güneydoğusunda yer alır. | Batman → LOC (1,00); Türkiye → LOC (1,00) |
| 11 | Marmara Üniversitesi öğrencisi Ege Demir Ankara'ya gitti. | Marmara Üniversitesi → ORG (1,00); Ege Demir → PER (0,92); Ankara → LOC (1,00) |
| 12 | Anadolu İstanbul'da yeni bir şube açtı. | Anadolu → LOC (1,00); İstanbul → LOC (0,58) |
| 13 | Zafer İzmir'de ailesiyle buluştu. | İzmir → LOC (1,00) |
| 14 | Mercedes Ahmet ile yeni bir anlaşma yaptı. | Mercedes → ORG (0,98); Ahmet → PER (0,36) |
| 15 | Türkiye gazetesi İstanbul'da yayımlanmaktadır. | Türkiye → ORG (0,93); İstanbul → LOC (1,00) |
| 16 | Fırat bugün okuldan erken çıktı. | Fırat → PER (0,96) |
| 17 | Fırat Nehri Türkiye'den geçmektedir. | Fırat Nehri → LOC (0,99); Türkiye → LOC (0,85) |
| 18 | Koç İstanbul'da yeni yatırımlar yapacağını açıkladı. | Koç → ORG (0,89); İstanbul → LOC (0,99) |
| 19 | Lale Ankara Üniversitesi'nde eğitim görüyor. | Ankara Üniversitesi → ORG (1,00) |
| 20 | Atlas bugün Antalya'ya uçtu. | Atlas → LOC (0,73); Antalya → LOC (1,00) |

Bu liste model başarım metriği değildir; bağlamsal güçlü ve zayıf yönleri gözlemlemek için hazırlanmış nitel bir kontroldür.

