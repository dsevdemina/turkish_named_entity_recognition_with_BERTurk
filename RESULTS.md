# Final Değerlendirme Sonuçları

Model, WikiANN Türkçe test bölümündeki 10.000 örnek üzerinde değerlendirilmiştir. Hesaplama `seqeval` kullanılarak varlık düzeyinde yapılmıştır.

| Metrik | Skor | Yüzde |
|---|---:|---:|
| Precision | 0,9123 | %91,23 |
| Recall | 0,9229 | %92,29 |
| F1 | 0,9176 | %91,76 |

## Eğitim Özeti

- Toplam epoch: 3
- Global step: 3.750
- Training loss: 0,1265
- Eğitim süresi: 396,05 saniye
- En iyi checkpoint: `berturk-ner/checkpoint-3750`
- En iyi doğrulama F1: 0,9207
- En iyi doğrulama precision: 0,9131
- En iyi doğrulama recall: 0,9284
- En iyi doğrulama accuracy: 0,9712

Final test değerleri notebook'un 24–25. hücrelerinde üretilmiş ve çıktı olarak kaydedilmiştir. Doğrulama bilgileri `berturk-ner/checkpoint-3750/trainer_state.json` dosyasında bulunur.

