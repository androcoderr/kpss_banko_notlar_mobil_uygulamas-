# KPSS Tarih Bilgi Kartları - Flutter Kaynak Kodu

Bu repository, KPSS (Kamu Personel Seçme Sınavı) Tarih dersine hazırlık için geliştirilmiş bir mobil uygulamanın Flutter kaynak kodlarını (`lib` klasörünü) içermektedir.

Uygulama, tarih bilgilerini verimli bir şekilde tekrar etmeyi ve öğrenmeyi kolaylaştırmayı amaçlar.

---

### Ekran Görüntüleri

*(Uygulamanın çalışan halinden birkaç ekran görüntüsü eklemeniz projenizi daha anlaşılır kılar.)*

![Ana Sayfa](BURAYA_EKRAN_GÖRÜNTÜSÜ_LİNKİ_KOY)
![Arama Sayfası](BURAYA_EKRAN_GÖRÜNTÜSÜ_LİNKİ_KOY)

---

### Temel Özellikler

* **Adil Bilgi Gösterimi:** Notlar, bir tur tamamlanana kadar her bilginin sadece bir kez gösterileceği şekilde karıştırılarak sunulur. Bu, tüm konulara eşit ağırlık verilmesini sağlar.
* **Kategoriye Göre Filtreleme:** Tarih konuları "Osmanlı Kuruluş", "Yükselme" gibi dönemlere ayrılarak istenilen kategoride çalışma imkanı sunar.
* **Favorilere Ekleme:** Önemli görülen bilgiler favorilere eklenerek daha sonra hızlıca tekrar edilebilir.
* **Arama:** Tüm notlar içinde anahtar kelime ile arama yapılabilir.
* **Tümünü Listeleme:** Bütün bilgilerin tek bir sayfada listelenmesi için ayrı bir ekran bulunur.

---

### Kullanım

Bu repository tam bir Flutter projesi değildir, yalnızca `lib` klasörünü içermektedir. Kodları çalıştırmak için aşağıdaki adımları izleyin:

1.  Bilgisayarınızda yeni bir Flutter projesi oluşturun:
    ```bash
    flutter create kpss_tarih_projem
    ```

2.  Yeni oluşturduğunuz projenin içindeki `lib` klasörünü silin.

3.  Bu repository'deki `lib` klasörünü, yeni oluşturduğunuz projenin ana dizinine kopyalayın.

4.  Projeyi çalıştırın:
    ```bash
    flutter run
    ```

---

### Kod Yapısı

* **`main.dart`**: Uygulamanın ana arayüzünü, sayfa geçişlerini (bottom navigation), state yönetimini ve tüm temel widget'ları içerir. Tarih verileri (`tumTarihNotlari` listesi) de bu dosyanın en altında yer almaktadır.
* **`all_notes.dart`**: AppBar'daki buton ile ulaşılan "Tüm Notlar" sayfasının kodlarını içerir.

---

### Kullanılan Teknolojiler

* **Flutter**
* **Dart**
  <img width="333" height="732" alt="{E8E77775-7098-4D85-959F-B2EE8CEA3706}" src="https://github.com/user-attachments/assets/9bd963d6-a69c-4c4e-b1aa-06e675d89723" />
<img width="330" height="742" alt="{7E856C6B-7E8F-4129-AC09-F54F1F209B5D}" src="https://github.com/user-attachments/assets/fe23b5ae-f0ec-42fb-86cd-2bc446a6f845" />
