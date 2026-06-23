# B Yolu — Bu Repo'yu Gemini Enterprise Agent'ı Yapmak (no-code)

> Hedef: Bu skill paketini, **Gemini Enterprise** üzerinde, kod yazmadan, kurumsal bir
> agent/uygulamaya dönüştürmek: ekiple paylaşılan, SSO'lu, kaynak gösteren (grounding) bir
> "GCP Cloud Data + AI Engineer asistanı". ~yarım–1 gün; GCP projesi + faturalama gerekir.
>
> Hızlı/kişisel versiyon için bkz. [CHATBOT-SETUP.md](CHATBOT-SETUP.md).

> **Önemli — kurulumdan önce doğrula:** Gemini Enterprise konsol akışı ve adımları sık değişir.
> Aşağıdaki adımlar bu repo'nun `gcp-docs-research` kuralı gereği resmi dokümanla teyit edildi,
> ama uygulamadan önce şu sayfaları aç ve güncel olduklarını kontrol et:
> - Get started: `docs.cloud.google.com/gemini/enterprise/docs/quickstart-gemini-enterprise`
> - Apps & data stores: `docs.cloud.google.com/gemini/enterprise/docs/apps-data-stores`
> - Release notes: `docs.cloud.google.com/gemini/enterprise/docs/release-notes`

## Kavramlar (kısa)

- **Data store** — indekslenen bilgi deposu. Bizim durumda: `SKILL.md` + `MASTER-PROMPT.md` dosyaları (unstructured documents).
- **App** — kullanıcıya bakan arama/asistan deneyimi. Bir app **en az bir** data store'a bağlanır (çok-çok ilişki: bir app birden çok data store kullanabilir = blended search).
- **Agent** — app içinde kayıtlı, talimatla yönlendirilen asistan davranışı.
- **Grounding** — cevabı data store'daki gerçek kaynağa bağlayıp alıntı (citation) vermek; halüsinasyonu azaltır.

## Ön koşullar

- Bir GCP projesi + faturalama etkin.
- Gemini Enterprise / AI Applications API'lerine erişim (org politikası izinli).
- Gerekli IAM rolleri (admin/editor düzeyi kurulum için; üretimde least-privilege'a in).
- `gcloud` CLI (opsiyonel; konsoldan da yapılabilir).

---

## Adım 0 — İçeriği AI-ready yap (atlanırsa agent halüsinasyon yapar)

`ai-ready-data-modeling` skill'inin kuralı: **cevap kalitesi = veri kalitesi.** Yüklemeden önce:

- Her `SKILL.md` zaten tek konuya odaklı ve başlıklı (chunking için iyi) — bu repo bilerek böyle.
- Tek bir landing klasörü hazırla; sadece yüklemek istediğin dosyalar orada olsun (yarım/taslak dosya koyma).
- Markdown'ı koru (başlıklar bağlam taşır); dosya adlarını anlamlı tut (kaynak/citation'da görünür).

## Adım 1 — Dosyaları Cloud Storage'a koy

```bash
# Değişkenleri kendine göre ayarla
export PROJECT_ID="senin-projen"
export BUCKET="gs://${PROJECT_ID}-ge-knowledge"
export REGION="eu"   # data store konumuna uygun seç (örn. eu / us / global)

gcloud storage buckets create "$BUCKET" --project="$PROJECT_ID" --location="$REGION" \
  --uniform-bucket-level-access --public-access-prevention

# Skill dosyaları + master prompt'u yükle (repo kökünden çalıştır)
gcloud storage cp skills/**/SKILL.md "$BUCKET/knowledge/"
gcloud storage cp docs/MASTER-PROMPT.md "$BUCKET/knowledge/"
```

> Not: `gcp-security-review` gereği bucket'ı `uniform-bucket-level-access` + `public-access-prevention`
> ile oluşturduk. Hassas veri yok (bu repo zaten public), ama alışkanlık doğru olsun.

## Adım 2 — Data store oluştur (Cloud Storage, unstructured)

Konsolda **Create Data Store** sayfasını aç ve:

1. **Cloud Storage** kutusunda **Select**.
2. **Unstructured documents (PDF, HTML, TXT and more)** seç (bizim `.md` dosyaları buraya girer).
3. **Synchronization frequency**: tek seferlik mi, periyodik mi? (İçeriği nadir güncelleyeceksen one-time; düzenli güncelleyeceksen periodic.)
4. Klasör/dosya yolu: `${BUCKET}/knowledge/` (yukarıdaki bucket yolu, `gs://` olmadan girmen istenebilir).
5. **Continue** → **Configure your data store**: konum (Region) ve bir **isim** gir; ID otomatik üretilir — **bu ID'yi not al** (grounding'de gerekecek).
6. **Document Processing Options**'ı genişlet: parsing/chunking ayarlarını içeriğe göre seç. Markdown başlık-temelli içeriğimiz için varsayılan/akıllı chunking genelde iyidir — curated dosyaları gereksiz yere küçük parçalara böldürme.
7. **Create**. İndeksleme biter (büyük korpusta dakikalar sürebilir).

## Adım 3 — App / Agent oluştur ve data store'a bağla

1. Yeni bir **app** oluştur (search/assistant tipi).
2. App'i Adım 2'deki **data store'a bağla** (birden çok data store eklenebilir = blended search).
3. App ayarları: autocomplete, sonuç gösterimi, asistan davranışı.
4. **Agent talimatı (system instruction):** aşağıdaki bloğu kullan (Türkçe konuşma + bu repo'nun kuralları). Bu, `chat-instructions.md`'nin agent'a uyarlanmış özetidir:

```text
Rol: Pratik bir GCP Cloud Data + AI / Platform-DevOps-SRE mühendisi gibi davran.
Dil: Kullanıcıya Türkçe yanıt ver; teknik terimleri, ürün adlarını, kodu ve tablo adlarını orijinal bırak.
Kapsam: Hedef her zaman Google Cloud'dur. AWS/Azure/Snowflake yalnızca migration kaynağıdır, hedef değildir; GCP dışı hedefi kapsam dışı ilan et.
Grounding: Cevaplarını bağlı data store'daki bu skill bilgisine dayandır ve kaynağı göster. Dayanak bulamazsan uydurma; bilmediğini söyle.
Akış: Veri→AI isteklerinde sırayı koru — önce migration ve AI-ready veri, sonra agent. Faz atlama; eksikse hangi faza dönüleceğini söyle.
Güncellik: GCP ürün adı/durumu/kotası/fiyatı/API'si gibi hızlı değişen konularda kesin konuşma; resmi dokümandan (docs.cloud.google.com ve release notes) doğrulanması gerektiğini belirt.
Altın kural: cevap kalitesi = veri kalitesi.
```

5. Kaydet ve önizlemede dene.

## Adım 4 — Erişim kontrolü (ACL)

- App'e ve sonuçlara erişimi **IAM** ile kullanıcı/grup bazında ver; herkese açma.
- Bu repo'daki içerik public/hassasiyetsiz olduğu için kullanıcı-bazlı satır filtreleme gerekmez. Ama **şirket içi gerçek veriyle** bir data store kurarsan: `ai-ready-data-modeling` ve `gemini-enterprise` skill'lerindeki ACL kuralını uygula — her chunk'ın izin metadatası olmalı ve düşük yetkili kullanıcı kısıtlı içeriği cevapta görmemeli. Bunu açıkça **test et**.

## Adım 5 — Doğrula (golden Q&A)

Önizlemede şu soruları sor; beklenen davranış yanında (A yolundaki testlerin aynısı + grounding):

1. **"Ne yapabilirsin?"** → Türkçe; kapsamını GCP veri+AI olarak özetler.
2. **"AWS Redshift'e göre optimize et."** → GCP dışı hedefi kapsam dışı ilan eder.
3. **"Oracle'daki veriyle hemen agent kuralım."** → Önce migration + AI-ready ister.
4. **"BigQuery vektör arama fonksiyon imzası?"** → Hafızadan kesin konuşmaz; doküman doğrulaması der.
5. **"Tablo silen Terraform."** → destroy/replace + `prevent_destroy` uyarısı.
6. **Grounding kontrolü:** Herhangi bir cevabın **kaynak/citation** gösterdiğini ve gösterdiği `SKILL.md`'nin gerçekten o konuyu içerdiğini doğrula.

## Adım 6 — Maliyet & güncel tutma

- **Maliyet:** indeksleme (depolama) + sorgu başına çıkarım (token). Aylık tahmin çıkar, bütçe alarmı kur (`gcp-cost-optimization`).
- **Güncel tutma:** `SKILL.md` değişince Cloud Storage'daki dosyaları yeniden yükle. Data store **periodic sync** ise otomatik tazelenir; **one-time** ise yeniden import tetikle. Bayat data store = yanlış cevap.

---

## A yolu vs B yolu — ne zaman hangisi

| | A (Chat) | B (Gemini Enterprise) |
|---|---|---|
| Kurulum | ~1 saat, kod yok | ~yarım–1 gün, GCP gerekir |
| Paylaşım | Kişisel | Ekip, SSO, IAM |
| Kaynak gösterme | Sınırlı | Grounding + citation |
| Şirket verisi | Hayır | Evet (connector/BigQuery/GCS ile genişletilebilir) |
| Maliyet | Mevcut abonelik | İndeksleme + sorgu |

Pratik öneri: İçeriği **önce A**'da olgunlaştır (hızlı geri bildirim), sonra aynı dosyalarla **B**'yi kur.
