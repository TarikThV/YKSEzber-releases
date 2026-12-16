# YKSEzber

YKSEzber, YKS'ye hazırlanan öğrenciler için geliştirilmiş, aralıklı tekrar temelli bir Android ezber uygulamasıdır. Ders kitaplarına dayanan içerik paketlerini FSRS-6 algoritmasıyla planlar: her kart, unutulmak üzere olduğu güne yerleştirilir; böylece kısa günlük oturumlarla kalıcı öğrenme hedeflenir.

Uygulama tamamen çevrimdışı çalışır. Hesap, sunucu ya da reklam yoktur; tüm ilerleme cihazda kalır.

Bu depo yalnızca uygulamanın kurulum dosyalarını (APK) ve içerik paketlerini dağıtır.

## İndirme

En güncel sürüm: **[Sürümler sayfası](../../releases/latest)**

Her sürümde iki tür dosya bulunur:

| Dosya | Açıklama |
|---|---|
| `YKSEzber-vX.Y.Z.apk` | Uygulamanın kurulum dosyası |
| `<paket>.json` | O sürümle birlikte yayımlanan içerik paketleri |

## Kurulum

1. Sürümler sayfasından `.apk` dosyasını telefona indirin.
2. Dosyayı açın. Android, bilinmeyen kaynaklardan kurulum izni isterse izin verin.
3. Kurulum tamamlanınca uygulamayı açın.

**Güncelleme:** Yeni sürümü, eski uygulamayı **kaldırmadan** doğrudan üzerine kurun. Uygulamayı kaldırmak tüm çalışma geçmişini siler.

> Not: 1.0 – 1.2.0 sürümleri hata ayıklama (debug) derlemesidir ve 1.4.0 ile sonraki sürümlere göre daha yavaş çalışır. Güncel sürümün kullanılması önerilir. 1.3.x düzeltmeleri 1.4.0 sürümüne dahildir.

## İçerik paketlerinin yüklenmesi

1. Sürüm sayfasından istediğiniz `.json` paketlerini indirin.
2. Uygulamada sol menü → **Paketler** → **Paket yükle** adımlarını izleyin.
3. Bir ya da birden çok dosyayı seçip onaylayın.

Biyoloji temel paketi uygulamaya gömülü gelir. Paketler; ezber kartı, çoktan seçmeli ve boşluk doldurma türlerinde biyoloji, kimya, fizik ve matematik derslerini kapsar. Kitap paketleri MEB ders kitaplarından hazırlanmış ve kitapla karşılaştırılarak denetlenmiştir.

## Özellikler

| Mod | Açıklama |
|---|---|
| Ezber kartı | Ön yüz – arka yüz kartları, dört düzeyli değerlendirme ile aralıklı tekrar. |
| Çoktan seçmeli | Beş şıklı, ÖSYM tarzı sorular. |
| Boşluk doldurma | Türkçe karakter kullanılmadan yazılan ve rakam/yazı biçimindeki cevapları kabul eden cümle tamamlama. |
| Bulmaca | Konunun kelimelerinden üretilen çengel bulmaca. |
| Eşleştir | Terim–tanım eşleştirme oyunu. |

Bunlara ek olarak: zorlanılan kartlar için **Yanlışlarım turu**, ders ve sınav bazında **istatistik** ve **çalışma takvimi**, **YKS geri sayımı**, günün durumuna göre **hatırlatma bildirimleri** ve görselli sorularda **tam ekran büyütme**.

## Gereksinimler

Android 8.0 (API 26) ve üzeri.

## Sürüm geçmişi

| Sürüm | Öne çıkanlar |
|---|---|
| 1.6.0 | Bulmaca ve Eşleştir modları, görsel büyütme, çoklu paket yükleme, yönlendiren bildirimler |
| 1.5.0 | Yanlışlarım turu, çalışma takvimi, YKS geri sayımı |
| 1.4.0 | Akıcılık iyileştirmeleri, geçiş animasyonları, yeni logo ve mod simgeleri |
| 1.2.0 | Paket ayrıntıları ekranı, görselli kartlar |
| 1.1.0 – 1.1.2 | Çoktan seçmeli ve boşluk doldurma modları, ders–sınav sekmeleri, paket yönetimi |
| 1.0.0 | Biyoloji ezber kartlarıyla ilk sürüm |

Her sürümün ayrıntılı değişiklik listesi ilgili sürüm sayfasındadır.
