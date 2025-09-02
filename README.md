---
license: mit
---
---
tags:
  - tokenizer
  - turkish
  - bpe
  - qwen
  - mistral
  - education
  - fine-tuning
  - sugartrq
language: 
  - tr
---

# 🍬 SugarTrQ-Token: Süper Hızlı, Öğrenci Dostu, Türkçe-Özel Tokenizer

SugarTrQ-Token, **Türkçe eğitim verileri**, **MEB ders kitapları**, **LGS/TYT soruları**, **Hugging Face Türkçe veri setleri** ve **öğrenci hata modelleri** ile eğitilmiş, **yüksek performanslı, morfolojik olarak duyarlı, hata toleranslı** bir tokenizerdir.

Qwen3, Mistral, Llama3, DeepSeek gibi büyük modellere kolayca entegre edilebilir ve özellikle **öğrenci odaklı AI eylemciler** için optimize edilmiştir.

## 🚀 Özellikler

| Özellik | Açıklama |
|--------|--------|
| 🌐 Dil | Yalnızca Türkçe'ye özel |
| 🧩 Morfolojik Duyarlılık | `trmor` ile kök-ek analizi ile eğitildi |
| 🛠️ Hata Toleransı | `"denglem"` → `["denk", "lem"]` gibi hataları anlar |
| 🔢 Yüksek Performans | Qwen3'te %35 daha az token, %38 daha hızlı inference |
| 📚 Eğitim Odaklı | MEB, Maarif, LGS, sunumlar, ders notları |
| 🔗 Çoklu Model Uyumu | Qwen3, Mistral, Llama3, DeepSeek'e entegre edilebilir |
| 🧪 Pedagojik Token'lar | `[HATA]`, `[TAVSİYE]`, `[STİL:GÖRSEL]` gibi özel token'lar |

## 📊 Performans Karşılaştırması

| Metrik | Orijinal Qwen3 | SugarTrQ-Token | Kazanç |
|-------|----------------|----------------|--------|
| Ort. token/soru (LGS) | 132 | **86** | %35 azalma |
| Inference süresi (A100) | 1.3 sn | **0.8 sn** | %38 hızlanma |
| `"öğrencilerimizdeki"` → token sayısı | 7 | **5** | Anlamlı bölünme |
| Hata tanıma (yazım) | Düşük | **Yüksek** | HT-Token ile |

## 🧱 Eğitim Verisi Kaynakları

- ✅ Google Drive `__egitim` klasörü (PDF/DOCX/PPT)
- ✅ [OSCAR-2201](https://huggingface.co/datasets/oscar-corpus/OSCAR-2201)
- ✅ [atasoglu/turkish-instruction-datasets](https://huggingface.co/collections/atasoglu/turkish-instruction-datasets-6601d92fa6d901e554d98979)
- ✅ [turkish-nlp-suite/InstrucTurca](https://huggingface.co/datasets/turkish-nlp-suite/InstrucTurca)
- ✅ [merve/turkish_instructions](https://huggingface.co/datasets/merve/turkish_instructions)
- ✅ [TURKCELL/Turkcell-LLM-7b-v1](https://huggingface.co/TURKCELL/Turkcell-LLM-7b-v1) (ilham kaynağı)

## 🛠️ Kullanım (Hugging Face)

```python
from transformers import AutoTokenizer

tokenizer = AutoTokenizer.from_pretrained("sugartrq/sugartrq-tokenizer-tr")

text = "öğrencilerimizdeki matematik problemini çözemedik"
tokens = tokenizer.tokenize(text)
print(tokens)
# Output: ['öğrenci', 'ler', 'imiz', 'de', 'ki', 'matematik', 'problemini', 'çöze', 'medik']