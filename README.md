# Turkish Named Entity Recognition with BERTurk

Bu proje, Türkçe metinlerde adlandırılmış varlık tanıma (Named Entity Recognition, NER) yapmak için **BERTurk** modelini WikiANN Türkçe veri kümesi üzerinde ince ayarlar. Model; kişi (`PER`), konum (`LOC`) ve kurum (`ORG`) varlıklarını belirler.


## Veri Kümesi ve Model

- Veri kümesi: `unimelb-nlp/wikiann`, Türkçe (`tr`)
- Eğitim / doğrulama / test: 20.000 / 10.000 / 10.000 cümle
- Temel model: `dbmdz/bert-base-turkish-cased`
- Etiketler: `O`, `B-PER`, `I-PER`, `B-ORG`, `I-ORG`, `B-LOC`, `I-LOC`


## Kurulum

Python 3.10+ önerilir. CUDA destekli PyTorch, eğitimi hızlandırır; tahmin CPU üzerinde de çalışabilir.

```bash
pip install -r requirements.txt
```

Notebook'u Jupyter ile açıp hücreleri sırayla çalıştırın:

```bash
jupyter notebook Turkish_Named_Entity_Recognition_with_BERTurk.ipynb
```

Notebook veri kümesini Hugging Face Hub'dan indirir, modeli eğitir, test kümesini değerlendirir ve modeli `berturk-ner-final/` dizinine kaydeder.

## Final Test Sonuçları

| Precision | Recall | F1 |
|---:|---:|---:|
| %91,23 | %92,29 | %91,76 |

Bu değerler WikiANN Türkçe test kümesi üzerinde, en iyi doğrulama F1 skoruna sahip checkpoint yüklenerek elde edilmiştir. Ayrıntılar için [`RESULTS.md`](RESULTS.md) dosyasına bakın.

## Kayıtlı Modelle Tahmin

```python
from transformers import AutoModelForTokenClassification, AutoTokenizer, pipeline

model_path = "./berturk-ner-final"
tokenizer = AutoTokenizer.from_pretrained(model_path)
model = AutoModelForTokenClassification.from_pretrained(model_path)
ner = pipeline(
    "token-classification",
    model=model,
    tokenizer=tokenizer,
    aggregation_strategy="simple",
)

print(ner("Mustafa Kemal Atatürk Ankara'da yaşamıştır."))
```

Beklenen temel çıktı: `Mustafa Kemal Atatürk → PER`, `Ankara → LOC`.

## Notlar

- Manuel örnekler özellikle kişi/yer/kurum anlamı bağlama göre değişebilen sözcükler içerir.
- `berturk-ner/` eğitim checkpoint'lerini, `berturk-ner-final/` teslimde kullanılacak final modeli içerir.


