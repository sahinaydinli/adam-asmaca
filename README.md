# adam-asmaca
Programlamaya Giriş dersi için Python (random, json, os) ile geliştirilmiş; kategori seçimi, ipucu sistemi, Türkçe karakter desteği ve kalıcı yüksek skor tablosuna sahip terminal tabanlı Adam Asmaca oyunu. Geliştirme ve hata ayıklama sürecinde yapay zekadan (Gemini) yararlanılmıştır.
## Proje Nasıl Geliştirildi?

Bu proje, Programlamaya Giriş dersi kapsamında herhangi bir harici kütüphaneye ihtiyaç duymadan yalnızca Python'ın yerleşik standart modülleri (`random`, `json`, `os`) kullanılarak geliştirilmiştir. Geliştirme süreci 4 temel aşamada tamamlanmıştır:

1. **Veri Yapısı ve Kelime Havuzu Tasarımı:** Oyuna çeşitlilik katmak amacıyla kelimeler tek bir liste yerine kategorilere ayrıldı. Kategori adını, kelimeleri ve her kelimeye ait ipuçlarını bir arada tutmak için iç içe **sözlük (`dict`) ve liste (`list`)** yapısından oluşan `KELIME_HAVUZU` oluşturuldu.
2. **Oyun Döngüsü ve ASCII Görselleştirme:** Oyuncunun 6 yanlış tahmin hakkını görsel olarak takip edebilmesi için 7 aşamalı `ADAM_GORSELLERI` listesi tanımlandı. `oyunu_baslat()` fonksiyonu içerisindeki `while can > 0` döngüsü ile kullanıcının tek harf tahmini, doğrudan tam kelime tahmini veya `İPUCU` komutu girmesi kontrol altına alındı.
3. **Türkçe Karakter Sorununun Çözülmesi (Debugging):** Test aşamasında Python'ın standart `.upper()` fonksiyonunun küçük `i` harfini İngilizce alfabeye göre büyük `I` harfine çevirdiği ve bu nedenle `"İZMİR"`, `"ESKİŞEHİR"` gibi kelimelerde eşleşme hatası oluştuğu fark edildi. Bu sorunu çözmek için `str.maketrans("iıüğşöç", "İIÜĞŞÖÇ")` tablosunu kullanan özel `turkce_buyuk_harf()` fonksiyonu yazıldı.
4. **Kalıcı Yüksek Skor Sistemi:** Program kapatıldığında kazanılan puanların kaybolmaması için `json` ve `os` modülleri entegre edildi. `skor_kaydet()` fonksiyonu ile oyuncu puanları büyükten küçüğe sıralanarak en iyi 5 skor `skorlar.json` dosyasında kalıcı hale getirildi.

## Yapay Zeka Kullanım Süreci

Geliştirme sürecinde yapay zeka (Gemini) aktif bir kodlama asistanı olarak kullanıldı:
- **Planlama:** Kodun tek bir karmaşık blok yerine okunabilir fonksiyonlara (`oyunu_baslat`, `skor_kaydet`, `kelime_tamamlandi_mi` vb.) bölünmesi planlandı.
- **Hata Ayıklama ve İyileştirme:** Çok kelimeli ifadelerde (`YAPAY ZEKA`, `KARA DELİK` gibi) kullanıcının boşluk karakterini tahmin etmek zorunda kalmaması ve Türkçe karakter dönüşüm hatalarının giderilmesi yapay zeka desteğiyle optimize edildi.
- **Özelleştirme:** Kodun çalışma mantığı incelendikten sonra Türkiye Şehirleri kategorisine Sakarya ve Muş gibi yeni şehirler ve ipuçları eklenerek kelime havuzu genişletildi.
