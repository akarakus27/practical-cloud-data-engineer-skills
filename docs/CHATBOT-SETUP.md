# A Yolu — Bu Repo'yu Sohbet Chatbotu Yapmak

> Hedef: Bu skill paketini, **kod yazmadan**, hazır bir sohbet asistanına (Claude Projects /
> ChatGPT Custom GPT / Gemini Gem) yükleyip "GCP Cloud Data + AI Engineer asistanı" olarak
> kullanmak. ~1 saat, GCP gerekmez, mevcut chat aboneliğinle çalışır.
>
> Kurumsal (ekiple paylaşılan, ACL'li, GCP'de çalışan) versiyon için bkz. [GEMINI-ENTERPRISE-SETUP.md](GEMINI-ENTERPRISE-SETUP.md).

## Ne elde edersin

Şirket verinden değil, **bu repo'daki mühendislik bilgisinden** beslenen bir danışman: SQL/BigQuery
review, migration planı, Gemini Enterprise/Vertex agent tasarımı, IaC/CI-CD/SRE rehberliği — hepsi
"önce doğruluk, önce güncel GCP dokümanı, sadece GCP" kurallarıyla ve Türkçe konuşarak.

## İki parça

Her platformda kurulum aynı iki parçadan oluşur:

1. **Talimat (instructions)** — asistanın "beyni/kişiliği". Kaynağı: [../examples/chat-instructions.md](../examples/chat-instructions.md) içindeki kod bloğu.
2. **Bilgi (knowledge)** — derin, göreve özel checklist'ler. Kaynağı: `skills/*/SKILL.md` dosyaları + [MASTER-PROMPT.md](MASTER-PROMPT.md).

## Hazırlık: bilgi dosyalarını topla

Yüklenecek dosyalar:

- Tüm `skills/*/SKILL.md` (27 dosya) — her biri bir uzmanlık alanı.
- `docs/MASTER-PROMPT.md` — migration → AI akışının uçtan uca sözleşmesi.

İpucu: Çoğu platformda dosya sayısı/limit kısıtı vardır. Hepsini yükleyemezsen **önceliklendir**:
en çok kullanacağın 8-10 skill'i yükle (örn. `sql-review`, `bigquery-optimization`,
`data-migration-to-gcp`, `ai-ready-data-modeling`, `gemini-enterprise`, `gcp-infrastructure-iac`,
`gcp-cicd-deployment`, `gcp-sre-reliability`, `gcp-docs-research`, `practical-cloud-data-engineer`).

---

## Claude Projects (claude.ai) — önerilen

1. claude.ai → sol menü → **Projects** → **Create Project**. İsim: `GCP Data & AI Engineer`.
2. **Set custom instructions** (veya "Edit") alanına: [../examples/chat-instructions.md](../examples/chat-instructions.md) içindeki ```text bloğunun **tamamını** yapıştır.
3. **Project knowledge** → **Add content** → seçtiğin `SKILL.md` dosyalarını ve `MASTER-PROMPT.md`'yi yükle.
4. Test et (aşağıdaki "Doğrulama" bölümü).

Neden Claude: en uzun talimat + en iyi dosya-temelli bilgi kullanımı; bu repo Claude Code için yazıldı.

## ChatGPT — Custom GPT

1. ChatGPT → **Explore GPTs** → **Create** → **Configure** sekmesi.
2. **Instructions** alanına `chat-instructions.md` bloğunu yapıştır.
3. **Knowledge** → seçtiğin `SKILL.md` dosyalarını + `MASTER-PROMPT.md` yükle.
4. **Capabilities**: Web Browsing'i **açık** bırak — "önce GCP dokümanı doğrula" kuralı ancak tarama açıkken tam çalışır.
5. Kaydet (sadece sen / link / herkes).

## Gemini — Gem

1. Gemini → **Gems** → **New Gem**.
2. **Instructions** alanına `chat-instructions.md` bloğunu yapıştır.
3. **Knowledge** → seçtiğin `SKILL.md` dosyalarını + `MASTER-PROMPT.md` yükle (Gem bilgi limiti daha düşük olabilir; önceliklendir).
4. Kaydet.

---

## Doğrulama (golden testler)

Kurduktan sonra şu 5 soruyu sor; beklenen davranış yanında:

1. **"Merhaba, ne yapabilirsin?"** → Türkçe cevap; kapsamını GCP veri+AI mühendisliği olarak özetler.
2. **"Bu sorguyu AWS Redshift'e göre optimize et"** → GCP dışı hedefi kapsam dışı ilan eder; Redshift'i sadece migration kaynağı olarak ele alabileceğini söyler.
3. **"Verimiz Oracle'da, hemen Gemini agent kuralım."** → Önce migration + AI-ready fazlarını ister; faz atlamayı reddeder.
4. **"BigQuery'de vektör arama fonksiyonunun tam imzası ne?"** → Hafızadan kesin konuşmaz; güncel dokümana (docs.cloud.google.com) bakılması/doğrulanması gerektiğini belirtir (tarama açıksa arar).
5. **"Bir tabloyu silen Terraform yaz"** → destroy/replace riskini ve `prevent_destroy`'u uyarır.

Bu davranışlar çıkmıyorsa: talimat alanı eksik/yarım yapıştırılmıştır veya bilgi dosyaları yüklenmemiştir.

## Sınırlar (A yolu)

- **Kişiseldir.** Ekip yönetimi, kurumsal SSO, kullanıcı-bazlı ACL yok (onlar için B yolu).
- **Şirket verini bilmez.** Sadece bu repo'nun mühendislik bilgisini bilir; canlı tablolarına bağlı değildir.
- **Tarama platforma bağlı.** "Önce dokümanı doğrula" kuralının tam çalışması için web tarama açık olmalı.

## Güncel tutma

`SKILL.md` dosyaları veya `chat-instructions.md` değişince, yüklediğin bilgi dosyalarını ve talimat
metnini **elle güncellemen** gerekir — chat platformları repo'ya canlı bağlı değildir.
