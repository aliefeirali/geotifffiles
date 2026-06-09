EO2DT STUDIO — HAZIR VERİ KÜTÜPHANESİ
=====================================

Studio'daki "Kütüphaneden seç" listesini bu klasördeki manifest.json besler.
Her kayıt için listede üç düğme çıkar:
  ↧ A'ya yükle / ↧ B'ye yükle  → dosyayı ARKA PLANDA çekip Studio'ya yükler
                                  (yalnızca CORS-açık kaynaklarda çalışır)
  İndir ↗                        → dosyayı yeni sekmede indirir; sonra
                                  indirilen .tif'i A/B kutusuna SÜRÜKLERSİN
                                  (her kaynakta çalışır, CORS gerekmez)

MANIFEST BİÇİMİ (manifest.json)
-------------------------------
[
  { "file": "yerel.tif",                          "label": "Yerel dosya" },
  { "url":  "https://.../uydu.tif",               "label": "Dış kaynak" }
]
  - "file" = BU klasördeki yerel dosya adı (sunucudan iner).
  - "url"  = dış kaynaktaki DOĞRUDAN .tif bağlantısı (http/https).
  - "label"= listede görünecek ad.
  - Liste boşsa ( [] ) kütüphane arayüzü gizli kalır.

OTOMATİK YÜKLEME (↧) İÇİN: CORS ŞART
------------------------------------
"↧ A'ya yükle" arka planda fetch() yapar; kaynağın
"Access-Control-Allow-Origin" başlığı göndermesi ZORUNLUDUR.
  ÇALIŞIR : Cloudflare R2 (egress ücretsiz), AWS S3 / Google Cloud Storage /
            Backblaze B2 — hepsinde CORS'u açık ayarlamak gerekir.
  ÇALIŞMAZ: GitHub Releases ve düz Google Drive linkleri — CORS göndermezler.
            Bunlarda "İndir ↗" kullan.
  CSP notu: dış "url" otomatik yükleme için, o kaynağın alan adını
            studio_inner.php > Content-Security-Policy > connect-src
            satırına eklemek gerekir. Hangi kaynağı seçtiğini söyle,
            tek satırı hazır verelim. ("İndir ↗" için CSP değişmez;
            yerel "file" için de gerekmez.)

GITHUB RELEASES (İNDİR ↗ YÖNTEMİ) — ÖZET
-----------------------------------------
1) github.com'da bir depo (repo) aç: New repository → ad (ör. eo2dt-veri),
   Public → Create.
2) Repo'da sağdaki "Releases" → "Create a new release" (ilk seferde
   "Draft a new release").
3) Tag ver (ör. v1) ve bir başlık yaz.
4) "Attach binaries..." alanına .tif dosyalarını sürükle (her biri ≤ 2 GB).
   Yüklenmelerini bekle, sonra "Publish release".
5) Yayınlanan release'te dosya adına SAĞ TIK → "Bağlantı adresini kopyala".
   Biçim: https://github.com/KULLANICI/eo2dt-veri/releases/download/v1/dosya.tif
6) Bu adresi manifest.json'a "url" olarak yaz.
7) Studio > Kütüphaneden seç > "İndir ↗" → iner → dosyayı A/B kutusuna sürükle.

PRATİK NOT
----------
100 MB × çok kullanıcı, kaynak ne olursa olsun her istemcide ağ/bellek
yüküdür. Alanı küçük tut veya 8-bit dışa aktar; indirme ve açılış hızlanır.
