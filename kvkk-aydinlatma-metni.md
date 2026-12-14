---
title: KVKK Aydınlatma Metni
---

# KVKK Aydınlatma Metni

Yürürlük tarihi: 14 Aralık 2026

Bu aydınlatma metni, 6698 sayılı Kişisel Verilerin Korunması Kanunu’nun (“KVKK”) 10. maddesi uyarınca, Althea mobil uygulamasının kullanıcılarını bilgilendirmek amacıyla veri sorumlusu Arda Şen tarafından hazırlanmıştır. İletişim: support@ardasenn.com.

## 1. Veri sorumlusu

Veri Sorumlusu: Arda Şen. İletişim e-postası: support@ardasenn.com. Sorulara 48 saat içinde yanıt verilir; yasal başvurular en geç 30 gün içinde sonuçlandırılır.

## 2. İşlenen kişisel veriler

- Kimlik ve hesap verileri: rastgele hesap kimliği, e-posta adresi (e-posta kodu, Google veya Apple ile girişte) ve Google ile giriş seçilirse Google tarafından paylaşılan ad/profil fotoğrafı bağlantısı.
- Görsel ve kişisel renk analizi verileri: renk ölçümü için gönderilen en fazla 3 gün ışığı selfie’si, Gerçekçi gör kullanıldığında gönderilen deneme fotoğrafı, stilist sohbetinde isteğe bağlı eklenen fotoğraf, ölçülen cilt/alt ton/göz/saç değerleri, mevsim sonucu, SHA-256 fotoğraf parmak izleri ve test cevapları (cinsiyet tercihi dâhil).
- Gardırop, sohbet ve bildirim verileri: gardırop parça adları, hex renk kodları, parça türleri, hava etiketleri, kombin listeleri, stilist sohbeti istek tarihleri ve gönderdiğin yapay zekâ içerik bildirimleri.
- Satın alma ve kullanım verileri: abonelik planı (Plus/Max), satın alma tarihi, RevenueCat üzerinden mağaza satın alma kaydı, e-posta başına tek deneme için tek yönlü SHA-256 e-posta özeti ve yapay zekâ istek jeton/görsel sayıları.
- Güvenlik, yaş kontrolü ve isteğe bağlı analitik verileri: günlük hız sınırı için gizli anahtarlı IP özeti (HMAC-SHA256), Play Integrity jeton özeti (Android), cihaz içi yaş uygunluk durumu (varsayılan en az 16; Brezilya, Hindistan ve Çin’de 18 — ham doğum yılı sunucularımıza gönderilmez ve saklanmaz) ve Firebase Analytics / Crashlytics kayıtları (yalnızca izin verildiğinde; AB/AEA/BK/İsviçre’de varsayılan kapalı ve Ayarlar’dan yönetilebilir).

## 3. İşleme amaçları ve hukuki sebepler (KVKK Md. 5 ve Md. 9)

- Açık rıza (KVKK Md. 5/1 ve Md. 9): selfie’lerinin ve isteğe bağlı sohbet/deneme fotoğraflarının renk analizi, gerçekçi görsel üretimi ve fotoğrafa dayalı stil önerisi için yurt dışındaki üçüncü taraf yapay zekâ sağlayıcılarına aktarılması; isteğe bağlı Firebase Analytics ve Crashlytics verilerinin toplanması. Fotoğraf/AI rızasını Ayarlar’dan istediğin zaman geri çekebilirsin.
- Sözleşmenin kurulması veya ifası (KVKK Md. 5/2-c): hesabının oluşturulması ve eşzamanlanması, renk mevsiminin, paletinin ve gardırobunun saklanması, Plus/Max abonelik haklarının sunulması.
- Hukuki yükümlülük ve meşru menfaat (KVKK Md. 5/2-ç, 5/2-f): yaş sınırı uyumu, kötüye kullanım ve hız sınırı koruması, bildirilen yapay zekâ içeriklerinin incelenmesi ve mağaza iade itirazlarının yönetilmesi.

## 4. Hizmet sağlayıcılar ve yurt dışına aktarım (KVKK Md. 9)

| Sağlayıcı | Ülke / Bölge | Aktarılan veri ve amaç | Saklama süresi |
|---|---|---|---|
| Anthropic | Amerika Birleşik Devletleri | Renk ölçümü için selfie’ler ve test cevapları; stilist sohbeti için palet, gardırop adları, son 10 mesaj ve izinli isteğe bağlı fotoğraf | Sunucumuzda saklanmaz; standart API saklaması en fazla 30 gün, varsayılan olarak eğitimde kullanılmaz |
| fal.ai | Amerika Birleşik Devletleri | Gerçekçi gör (Plus/Max) için deneme fotoğrafı ve seçilen saç/makyaj hex renk kodları | X-Fal-Store-IO: 0 (saklamama) başlığı ile gönderilir; yaşam süresi 60 saniye |
| OpenAI (fal.ai üzerinden) | Amerika Birleşik Devletleri | Görsel modeli tarafından işlenen deneme fotoğrafı ve renk komutu | Standart kötüye kullanım denetimi en fazla 30 gün; varsayılan olarak eğitimde kullanılmaz |
| Supabase | Avrupa Birliği / Amerika Birleşik Devletleri | Hesap, e-posta, renk sonuçları, gardırop, gerçekçi görsel ve sohbet istek tarihleri, kullanım kayıtları, AI bildirimleri, hız sınırı özetleri | Hesap verileri silinene kadar; kullanılmayan misafir hesapları, gerçekçi görsel/sohbet istek tarihleri, AI bildirimleri, kullanım kayıtları ve eski sayaçlar 30 günde otomatik silinir |
| Resend | Amerika Birleşik Devletleri | Tek kullanımlık giriş kodunu iletmek için e-posta adresi | Sağlayıcının standart işlem kaydı süresi boyunca |
| RevenueCat | Amerika Birleşik Devletleri | Abonelik hakları ve iade desteği için rastgele hesap kimliği ve mağaza satın alma kayıtları | Abonelik kaydı ve mağaza uyumu süresince |
| Google LLC (Play, Giriş, Firebase) | Amerika Birleşik Devletleri / Küresel | Android Play Integrity ve Play Age Signals; isteğe bağlı Google ile Giriş; isteğe bağlı Firebase Analytics (reklam kimliği yok) ve Crashlytics | Analytics en fazla 14 ay; Crashlytics en fazla 90 gün; Integrity jeton özetleri 1–2 saat |
| Apple Inc. (App Store, Apple ile Giriş, Declared Age Range) | Amerika Birleşik Devletleri / Küresel | İsteğe bağlı Apple ile Giriş; App Store satın alma doğrulaması; iOS Declared Age Range sinyali (cihaz içi) | Apple gizlilik koşullarına göre |

## 5. Saklama süreleri, 30 günlük otomatik silme ve hesap silme

- Selfie’ler ve deneme fotoğrafları sunucumuzda asla saklanmaz. Yerel kopyalar yalnızca telefonundaki uygulama içinde kalır.
- Otomatik 30 günlük silme: 30 gün kullanılmayan misafir hesapları, gerçekçi görsel istek kayıtları (renders), stilist sohbeti istek tarihleri (chat_messages), süresi dolan operasyonel sayaçlar, yapay zekâ içerik bildirimleri, kullanım kayıtları ve eski bütünlük sayaçları 30 gün sonra otomatik silinir. Anahtarlı IP özetleri ve silinmiş hesapların kimliksiz sayaçları 25 saat içinde temizlenir.
- Hesap silmede gerçek silme: Ayarlar > Hesabımı sil işlemi; hesabını, sonuçlarını, gardırobunu, kombinlerini, kullanım kayıtlarını, AI bildirimlerini ve kişisel tanımlayıcıları sunucumuzdan anında siler, deneme kaydındaki kullanıcı kimliği bağını kaldırır ve tüm selfie’leri, gerçekçi görselleri, kıyafet fotoğraflarını, sohbet geçmişini ve önbellekleri telefonundan temizler. Yalnızca kimliksiz günlük tavan tarihleri (25 saat içinde otomatik silinir) ve tek yönlü deneme e-posta özeti kalır.

## 6. KVKK Madde 11 kapsamındaki hakların

KVKK’nın 11. maddesi uyarınca; kişisel verilerinin işlenip işlenmediğini öğrenme, bilgi talep etme, işlenme amacını öğrenme, yurt içinde veya yurt dışında aktarıldığı üçüncü kişileri bilme, eksik/yanlış işlenmişse düzeltilmesini isteme, 7. madde şartlarında silinmesini/yok edilmesini talep etme, otomatik sistemlerle aleyhine çıkan sonuca itiraz etme ve kanuna aykırı işleme nedeniyle zararın giderilmesini talep etme haklarına sahipsin. Fotoğraf/AI rızanı Ayarlar’dan her zaman geri çekebilir ve Kişisel Verileri Koruma Kurumu’na şikâyette bulunabilirsin. Başvuru: support@ardasenn.com.
