# Plan: Hesap Takip'i yeniden yazma

Hesap Takip baştan yazılacak. Formlar, arayüz ve görünüm de değişecek. Bu dosya yeni bir sohbete başlarken nereden devam edileceğini anlatır. Kullanıcıyla Türkçe konuşulur ve kısa cevap tercih edilir.

**Durum (7 Ara 2026):** Teknik kararlar verildi. Yazmaya henüz başlanmadı; başlama zamanına kullanıcı karar verecek.

## Eski uygulama
| Konu | Ayrıntı |
|---|---|
| Teknoloji | Flutter Web + Firebase Firestore, GitHub Pages'te yayında (`v1.2.0-dev` dalı, `.github/workflows/main.yml`) |
| Kod | Yaklaşık 28.500 satır Dart. `lib/screens/on_hazirlik_ekrani.dart` tek başına 15.521 satır; hesaplar ekran kodunun içine gömülü. |
| Firestore koleksiyonları | `subeler`, `gunluk`, `ayarlar`, `bekleyen_transferler`, `roller`, `kullanicilar`, `gerceklesen_giderler`, `odemeyontemleri`, `kilitler` |
| Firebase projesi | `kasa-takip-7c650` |
| Bilinen sorunlar | Parolalar Firestore'da düz metin, kontrolü tarayıcıda yapılıyor; parola localStorage'da tutuluyor; Groq API anahtarı istemciye açık; yetkiler sadece arayüzde. Bunların hepsi yeni yapıda yeniden tasarlanacak. |

## Kararlar
| Konu | Karar |
|---|---|
| Arayüz | Vite + React + TypeScript + Tailwind CSS; Puantaj (`oralozden-lang/puantaj`) ile aynı yapı |
| Veritabanı | Supabase, **Puantaj'dan ayrı yeni bir proje**, ücretsiz plan (500 MB) |
| Yetki | Supabase Auth (kullanıcı adı + parola, arka planda sahte e-posta) + RLS |
| Sunucu tarafı | Groq gibi anahtar gerektiren çağrılar Supabase Edge Function'da yapılır |
| Hesaplar | Puantaj'daki `src/hesap/` gibi ayrı dosyalarda ve testli (Vitest) |
| Yayın | Firebase Hosting, mevcut `kasa-takip-7c650` projesi; böylece adres değişmez. Vercel ve Cloudflare Türkiye'de açılmadığı için kullanılmıyor. |
| Otomatik yayın | GitHub Actions, Puantaj'daki `yayin.yml` ve `veritabani.yml` gibi |
| Yedekleme | Ücretsiz planda otomatik yedek yok; kendimiz kuracağız (ör. her gece GitHub Actions ile) |
| Fotoğraflar | Veritabanında değil Supabase Storage'da (1 GB), yüklemeden önce küçültülerek; gerekmiyorsa hiç saklanmaz |

Kapasite tahmini: Bir şubenin bir günü ~30–50 satır, yani şube başına yılda ~2–4 MB. 10 şube için 500 MB, 10 yıldan fazla yeter.

## Sıra
1. **Kural listesi:** Eski koddan iş kurallarını çıkar. Kullanıcı kontrol eder; yanlışları ve değişecekleri işaretler. Konular: banka parası (`brüt satış − Pulse toplamı`, bkz. `on_hazirlik_ekrani.dart:1617`), kasa/nakit, ödeme yöntemleri, POS kıyaslama, yemek kartları, döviz kasası, Pulse ve MyDominos girişleri, bekleyen transferler, harcamalar/ek giderler, gerçekleşen giderler, projeksiyon/tahmin, kilitler, geçmiş gün hakkı, roller ve yetkiler, raporlar ve Excel/PDF çıktıları.
2. **Şema:** Supabase tabloları ve RLS politikaları.
3. **Altyapı:** Yeni repo veya bu repoda yeni dal, Supabase projesi, Firebase Hosting ve GitHub Actions.
4. **Uygulama:** Önce giriş, şube seçimi ve günlük kasa girişi; sonra raporlar, projeksiyon ve yönetici paneli.
5. **Veri taşıma:** Firestore'dan Postgres'e tek seferlik script.
6. **Geçiş:** İki sistem bir süre paralel çalışır, raporlar tutunca eskisi kapatılır.
