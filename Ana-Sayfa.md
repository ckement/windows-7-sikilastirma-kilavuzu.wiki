#Genel Bakış
Bu sayfa, CIS Microsoft Windows 7 Benchmark v2.1.0 dokümanındaki konfigürasyon tavsiyelerinden bir bölümünü içermektedir.
#Tavsiyeler
##1. Bilgisayar Yapılandırması
###1.1 Yönetim Şablonları
####1.1.1 Windows Bileşenleri
#####1.1.1.1 BitLocker Drive Encryption
######1.1.1.1.1 İşletim Sistemi Sürücüleri
**'En kısa PIN uzunluğunu başlangıç için yapılandır'ı 'Etkin:7'yap**

_*Tanım:*_

Bu ilke ayarı bir Güvenilir Platform Modülü (TPM) başlatma PIN'i için en kısa uzunluk yapılandırmanıza izin verir. Bu ilke ayarı BitLocker'ı açtığınızda uygulanır. Başlatma PIN'inin en az 4, en çok 20 rakamlık bir uzunluğu olmalıdır.
Bu ilke ayarını etkinleştirirseniz, başlatma PIN'i ayarlanırken en az belirli bir sayıda rakam kullanılmasını isteyebilirsiniz.
Bu ilke ayarını devre dışı bırakır veya yapılandırmazsanız, kullanıcılar uzunluğu 4 ile 20 rakam arasında olan bir başlatma PIN'i yapılandırabilir.

_*Gerekçe:*_

Bitlocker PIN için F1-F10 tuşlarının kullanılmasını gerektirir. Bu da PIN'in her hanesi için 10 olasılık demektir. Uzun olmayan bir PIN kullanımı, saldırganın doğru PIN'i tahmin etme ihtimalini artırır.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *7*'yi seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\İşletim Sistemi Sürücüleri

######1.1.1.1.2 Sabit Veri Sürücüleri
**'En kısa PIN uzunluğunu başlangıç için yapılandır'ı 'Etkin:7'yap**

_*Tanım:*_

Bu ilke ayarı bir Güvenilir Platform Modülü (TPM) başlatma PIN'i için en kısa uzunluk yapılandırmanıza izin verir. Bu ilke ayarı BitLocker'ı açtığınızda uygulanır. Başlatma PIN'inin en az 4, en çok 20 rakamlık bir uzunluğu olmalıdır.
Bu ilke ayarını etkinleştirirseniz, başlatma PIN'i ayarlanırken en az belirli bir sayıda rakam kullanılmasını isteyebilirsiniz.
Bu ilke ayarını devre dışı bırakır veya yapılandırmazsanız, kullanıcılar uzunluğu 4 ile 20 rakam arasında olan bir başlatma PIN'i yapılandırabilir.

_*Gerekçe:*_

Bitlocker PIN için F1-F10 tuşlarının kullanılmasını gerektirir. Bu da PIN'in her hanesi için 10 olasılık demektir. Uzun olmayan bir PIN kullanımı, saldırganın doğru PIN'i tahmin etme ihtimalini artırır.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *7*'yi seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\İşletim Sistemi Sürücüleri

######1.1.1.1.3 Çıkarılabilir Veri Sürücüleri
_adımlar buraya gelecek_
#####1.1.1.2 Otomatik Kullan İlkeleri
_adımlar buraya gelecek_
#####1.1.1.3 Olay Günlüğü Hizmeti
######1.1.1.3.1 Uygulama
_adımlar buraya gelecek_
######1.1.1.3.2 Güvenlik
_adımlar buraya gelecek_
######1.1.1.3.3 Sistem
_adımlar buraya gelecek_
#####1.1.1.4 Windows Uzak Kabuk
_adımlar buraya gelecek_
#####1.1.1.5 Windows Gezgini
_adımlar buraya gelecek_
#####1.1.1.6 Windows Yükseltme
_adımlar buraya gelecek_
#####1.1.1.7 Kimlik Bilgileri Kullanıcı Arayüzü
_adımlar buraya gelecek_
#####1.1.1.8 Uzak Masaüstü Hizmetleri
######1.1.1.8.1 Uzak Masaüstü Oturumu Ana Bilgisayarı
#######1.1.1.8.1.1 Güvenlik
_adımlar buraya gelecek_
#######1.1.1.8.1.2 Aygıt ve Kaynak Yeniden Yönlendirmesi
_adımlar buraya gelecek_
######1.1.1.8.2 Uzak Masaüstü Bağlantısı İstemcisi
_adımlar buraya gelecek_
#####1.1.1.9 EvGrubu
_adımlar buraya gelecek_
####1.1.2 Sistem
#####1.1.2.1 Güç Yönetimi
######1.1.2.1.1 Uyku Ayarları
_adımlar buraya gelecek_
#####1.1.2.2 İnternet İletişim Yönetimi
######1.1.2.2.1 İnternet İletişimi ayarları
_adımlar buraya gelecek_
#####1.1.2.3 Uzaktan Yordam Çağrısı
_adımlar buraya gelecek_
#####1.1.2.4 Uzaktan Yardım
_adımlar buraya gelecek_
#####1.1.2.5 Grup İlkesi
_adımlar buraya gelecek_
#####1.1.2.6 Oturum Açma
_adımlar buraya gelecek_
###1.2 Windows Ayarları
####1.2.1 Güvenlik Ayarları
#####1.2.1.1 Yerel İlkeler
######1.2.1.1.1 Güvenlik seçenekleri
_adımlar buraya gelecek_
######1.2.1.1.2 Kullanıcı Hakları Ataması
_adımlar buraya gelecek_
#####1.2.1.2 Gelişmiş Denetim İlkesi Yapılandırması
######1.2.1.2.1 Denetim İlkeleri
#######1.2.1.2.1.1 Sistem
_adımlar buraya gelecek_
#######1.2.1.2.1.2 Nesne Erişimi
_adımlar buraya gelecek_
#######1.2.1.2.1.3 Oturum Açma/Kapatma
_adımlar buraya gelecek_
#######1.2.1.2.1.4 DS Erişimi
_adımlar buraya gelecek_
#######1.2.1.2.1.5 Ayrıntılı İzleme
_adımlar buraya gelecek_
#######1.2.1.2.1.6 İlke Değişimi
_adımlar buraya gelecek_
#######1.2.1.2.1.7 Hesap Yönetimi
_adımlar buraya gelecek_
#######1.2.1.2.1.8 Hesap Oturum Açma
_adımlar buraya gelecek_
#######1.2.1.2.1.9 Ayrıcalık Kullanımı
_adımlar buraya gelecek_
#####1.2.1.3 Gelişmiş Güvenlik ile birlikte Windows Güvenlik Duvarı
######1.2.1.3.1 Gelişmiş Güvenlik Özellikli Windows Güvenlik Duvarı
#######1.2.1.3.1.1 Windows Güvenlik Duvarı Özellikleri
########1.2.1.3.1.1.1 Özel Profil
_adımlar buraya gelecek_
########1.2.1.3.1.1.2 Ortak Profil
**''i '' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

########1.2.1.3.1.1.3 Etki Alanı Profili
**''i '' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

#####1.2.1.4 Hesap İlkeleri
######1.2.1.4.1 Hesap Kilitleme İlkesi
**''i '' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

######1.2.1.4.2 Parola İlkesi
**''i '' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

##2. Kullanıcı Yapılandırması
###2.1 Yönetim Şablonları
####2.1.1 Windows Bileşenleri
#####2.1.1.1 Ek Yöneticisi
**''i '' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

####2.1.2 Denetim Masası
#####2.1.2.1 Kişiselleştirme
**'Ekran koruyucuyu etkinleştir'i 'Etkin' yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd

**'Ekran koruyucu zaman aşımı'nı 'Etkin:900' ya da daha aşağı yap**

_*Tanım:*_

sdf

_*Gerekçe:*_

asd

_*İyileştirme:*_

asd



