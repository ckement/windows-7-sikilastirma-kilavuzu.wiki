# Windows 7 Türkçe Sıkılaştırma Kılavuzu
Bu wiki'deki sıkılaştırma adımları ABD Ulusal Standartlar ve Teknoloji Enstitüsü (NIST) tarafından yayınlanan dokümanlar baz alınarak hazırlanmıştır (kaynak: https://usgcb.nist.gov/usgcb/microsoft/download_win7.html). İlgili kaynakta 3 farklı referansa (USGCB, US DOD, SSLF) göre yapılması gereken ayarlar belirtilmiş, bu wiki'de de bu 3 referansa sadık kalınmıştır. Çok sayıda ayar olduğu için adımlar tablo halinde verilmiştir. Adımlara aşağıdaki linklerden erişilebilir.

[Sayfa-1][1]

[Sayfa-2][2]

[Sayfa-3][3]

[Sayfa-4][4]

[1]: www.abc.com
[2]: www.asd.com

## Tablo Sütunlarının Açıklamaları
#### İlke Dizini:
"Yerel Grup İlkesi Düzenleyicisi" içerisinde ilgili ilkeye (policy) nasıl ulaşabileceğiniz burada belirtilmiştir.
#### İlke Adı:
İlgili ilke dizininin altında hangi ilkenin ayarlanacağı burada belirtilmiştir.
#### Windows 7 USGCB / DOD / SSLF:
Bu sütunda 3 farklı referansın önerdikleri ayar belirtilmiştir. Burada belirtilen ayarlar çoğu zaman ilgili ilkenin seçeneklerinden biri olarak karşımıza çıkar. Ancak, bazıları (Örn: URL'ler) el ile girilmektedir.
## Yerel Grup İlkesi Düzenleyicisi'ne erişim
Yerel Grup İlkesi Düzenleyicisi'ne Windows+R tuşlarına basarak çıkan ekranda "gpedit.msc" yazarak, ya da direkt Windows dizininden (Örn: "C:\Windows\System32\gpedit.msc") erişebilirsiniz.

