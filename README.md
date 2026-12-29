# SecPatch-AI

SecPatch-AI, farklı programlama dillerindeki kod parçalarını güvenlik açısından inceler. RAG açıkken proje veri kümesinden ilgili örnekleri getirir ve bunları yerel Ollama modeline bağlam olarak iletir. RAG kapalı mod aynı kodun ve model ayarlarının referanssız sınanmasını sağlar.

## Grup bilgileri

| Alan | Bilgi |
| --- | --- |
| Grup numarası | 7 |
| Üyeler | Adem Can Berkyürek, Ahmet Çağatay Ertürk, Nazlı Hilal Irmak |
| Grup temsilcisi | Nazlı Hilal Irmak |

## Teslim paketi

[rag.zip](rag.zip) dosyasını indir ve aç. Arşivin kökündeki `how_to_implement.md`, mevcut Ollama kurulumu ve Ubuntu WSL için model indirme, 768 boyutlu embedding üretme, 22 kayıtlık ChromaDB indeksi oluşturma ve örneği çalıştırma adımlarını içerir.

| Bileşen | Ollama etiketi |
| --- | --- |
| Embedding | `unclemusclez/jina-embeddings-v2-base-code:f16` |
| Kod inceleme | `qwen3:4b-instruct-2507-q4_K_M` |

Kurulumdan sonra arşivin açıldığı dizinde aşağıdaki komutları çalıştır.

```bash
python analysis_cli.py --check-rag
python analysis_cli.py --input sample_input.json --rag both --output comparison_results.json
```

Örnek kodda beklenen bulgu `CWE-89`. RAG açık sonuç, bulunan referans kimliklerini de içerir.

## Lisans

Ekibin özgün proje kodu [MIT Lisansı](LICENSE) kapsamındadır. RAG veri kümesindeki üçüncü taraf örneklerin kaynak bilgileri ve lisansları arşivdeki `data/` dizininde korunur.
