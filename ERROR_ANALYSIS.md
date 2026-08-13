# Hata Analizi — 5 Örnek

Manuel cümlelerdeki anlam hedef kabul edilerek model çıktıları incelenmiştir. Bazı özel adlar bağlama göre farklı sınıflara girebildiğinden, beklenen etiket cümlenin amaçlanan okumasına göre verilmiştir.

| No | Cümle | Beklenen | Tahmin | Hata türü |
|---:|---|---|---|---|
| 1 | Umut Microsoft ile görüşme yaptı. | Umut → PER; Microsoft → ORG | Yalnızca Microsoft → ORG | Kaçırılan varlık |
| 2 | Paris bugün arkadaşlarıyla sinemaya gitti. | Paris → PER | Paris → LOC | Yanlış sınıf |
| 3 | Ford bugün Bursa'yı ziyaret etti. | Ford → ORG; Bursa → LOC | Yalnızca Bursa → LOC | Kaçırılan varlık |
| 4 | Van kedileri dünyaca ünlüdür. | Van → LOC; `kedileri` → O | Van kedileri → LOC | Varlık sınırı hatası |
| 5 | Zafer İzmir'de ailesiyle buluştu. | Zafer → PER; İzmir → LOC | Yalnızca İzmir → LOC | Kaçırılan varlık |

## Ayrıntılı Yorumlar

1. **Umut:** Türkçede hem yaygın sözcük hem kişi adı olarak kullanılabildiği için model bağlamdaki kişi anlamını kaçırmıştır. Daha fazla kişi adı örneği ve benzer bağlamlarla veri artırımı yardımcı olabilir.
2. **Paris:** WikiANN gibi ansiklopedik verilerde `Paris` çoğunlukla konum olarak görülür. Model bu baskın anlamı seçmiş, cümlede amaçlanan kişi adını göz ardı etmiştir. Daha açıklayıcı bağlam sınıf belirsizliğini azaltır.
3. **Ford:** Kurum adı, cümlede özne olsa da model tarafından bulunmamıştır. Yabancı marka/kurum adlarının farklı Türkçe ek ve fiil kalıplarıyla eğitime eklenmesi yararlı olabilir.
4. **Van kedileri:** Model doğru konum kökünü bulmuş ancak genel isim olan `kedileri` sözcüğünü de varlık kapsamına almıştır. Bu, sınıftan çok başlangıç/bitiş sınırı problemidir; sınır odaklı örnekler ve daha tutarlı açıklamalar iyileştirme sağlayabilir.
5. **Zafer:** Sözcüğün hem soyut isim hem kişi adı olması modelin varlığı tamamen kaçırmasına yol açmıştır. Fiil ve iyelik bağlamını güçlendiren örnekler, özel ad okumasını destekleyebilir.

## Genel Bulgular

- En belirgin sorun, sözlük anlamı da bulunan kişi adlarının (`Umut`, `Zafer`) kaçırılmasıdır.
- Model, baskın ansiklopedik anlamlara eğilimlidir (`Paris → LOC`).
- Çok sözcüklü yapılarda varlık sınırı gereğinden genişleyebilir (`Van kedileri`).
- Hata azaltmak için belirsiz özel adlar, kurum adları ve Türkçedeki ekli biçimler üzerinde dengeli veri artırımı önerilir.

