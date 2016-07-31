#Genel Bakış
Bu sayfa, CIS Microsoft Windows 7 Benchmark v2.1.0 dokümanındaki konfigürasyon tavsiyelerinden bir bölümünü içermektedir.
#Tavsiyeler
##1. Bilgisayar Yapılandırması
###1.1 Yönetim Şablonları
####1.1.1 Windows Bileşenleri
#####1.1.1.1 BitLocker Drive Encryption
######1.1.1.1.1 İşletim Sistemi Sürücüleri
**'En kısa PIN uzunluğunu başlangıç için yapılandır'ı 'Etkin:7' yap**

_*Tanım:*_

Bu ilke ayarı bir Güvenilir Platform Modülü (TPM) başlatma PIN'i için en kısa uzunluk yapılandırmanıza izin verir. Bu ilke ayarı BitLocker'ı açtığınızda uygulanır. Başlatma PIN'inin en az 4, en çok 20 rakamlık bir uzunluğu olmalıdır.
Bu ilke ayarını etkinleştirirseniz, başlatma PIN'i ayarlanırken en az belirli bir sayıda rakam kullanılmasını isteyebilirsiniz.
Bu ilke ayarını devre dışı bırakır veya yapılandırmazsanız, kullanıcılar uzunluğu 4 ile 20 rakam arasında olan bir başlatma PIN'i yapılandırabilir.

_*Gerekçe:*_

Bitlocker PIN için F1-F10 tuşlarının kullanılmasını gerektirir. Bu da PIN'in her hanesi için 10 olasılık demektir. Uzun olmayan bir PIN kullanımı, saldırganın doğru PIN'i tahmin etme ihtimalini artırır.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *7*'yi seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\İşletim Sistemi Sürücüleri\En kısa PIN uzunluğunu başlangıç için yapılandır
_*Etki:*_

Yoktur.

######1.1.1.1.2 Sabit Veri Sürücüleri
**'Sabit veri sürücüleri için parola kullanımını yapılandır'ı 'Devre Dışı' yap**

_*Tanım:*_

Bu ilke ayarı BitLocker ile korunan sabit veri sürücülerinde parola istenip istenmeyeceğini belirtir. Parola kullanılmasına izin vermeyi seçerseniz, parola kullanılmasını isteyebilir, parolaya karmaşıklık gereksinimleri dayatabilir ve parola için bir uzunluk alt sınırı yapılandırabilirsiniz. Karmaşıklık gereksiniminin devreye girmesi için Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Hesap İlkeleri\Parola İlkesi\ konumunda bulunan "Parola, karmaşıklık gereksinimlerini karşılamalıdır" Grup İlkesi ayarının da ayrıca etkinleştirilmesi gerekir.
        
Not: Bu ayarlar bir birimin kilidini açarken değil BitLocker'ı açarken uygulanır. BitLocker sürücünün kilidinin sürücüde bulunan koruyuculardan herhangi bir ile açılmasına izin verir.

Bu ilke ayarını etkinleştirirseniz, kullanıcılar tanımladığınız parola gereksinimlerini karşılayan bir parola yapılandırabilir. Parola kullanılmasını istemek için "Sabit veri sürücüleri için parola iste"'yi seçin. Parolanın karmaşıklığı ile ilgili gereksinimler dayatmak için "Karmaşıklık iste"'yi seçin.

"Karmaşıklık iste" seçildiğinde, parolanın karmaşıklığını doğrulamak için BitLocker açık olduğunda bir etki alanı denetleyicisine bağlantı gerekir. "Karmaşıklığa izin ver" seçildiğinde, karmaşıklığın ilkenin belirlediği kurallara uygun olduğunu doğrulamak için bir etki alanına bağlanmaya çalışılır, ancak hiçbir etki alanı bulunamazsa, karmaşıklık düzeyine bakılmaksızın parola kabul edilir ve sürücü, koruyucu olarak bu parola kullanılarak şifrelenir. "Karmaşıklığa izin verme" olarak ayarlandığında, hiçbir parola karmaşıklık doğrulaması yapılmaz.

Parolaların en az 8 karakter olması gerekir. Parolalar için daha yüksek bir uzunluk alt sınırı yapılandırmak için, istediğiniz karakter sayısını "Parola uzunluğu alt sınırı" kutusuna girin.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcının parola kullanmasına izin verilmez.

Bu ilke ayarını yapılandırmazsanız, parolalar, parola karmaşıklık gereksinimi içermeyen ve yalnızca 8 karakter gerektiren varsayılan ayarlarla desteklenir.

Not: FIPS uyumluluğu etkinleştirilirse parola kullanılamaz. Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Yerel İlkeler\Güvenlik Seçenekleri konumundaki "Sistem kriptografisi: Şifreleme, karma değerler ve imzalama için FIPS uyumlu algoritmaları kullan" ilke ayarı FIPS uyumluluğunun etkinleştirilip etkinleştirilmediğini belirtir.

_*Gerekçe:*_

Sözlük saldırısı kullanılarak, bir sürücünün kilidini açacak şifre elde edilebilir. Bu tip BitLocker şifreleri TPM tarafından sağlanan sözlük saldırılarına karşı korunma özelliğine sahip olmadığından, brute-force saldırılarına karşı bir mekanizma bulunmamaktadır.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\Sabit Veri Sürücüleri\Sabit veri sürücüleri için parola kullanımını yapılandır

_*Etki:*_

BitLocker'ı konfigüre ederken şifre opsiyonu devre dışı olacaktır.

######1.1.1.1.3 Çıkarılabilir Veri Sürücüleri
**'Çıkarılabilir veri sürücülerinde akıllı kart kullanımını yapılandır'ı 'Etkin:Seçili' yap**

_*Tanım:*_

Bu ilke ayarı bir bilgisayardaki BitLocker ile korunan çıkarılabilir veri sürücülerine kullanıcı erişiminde kimlik doğrulama için akıllı kartlar kullanılıp kullanılamayacağını belirtmenize izin verir.

Bu ilke ayarını etkinleştirirseniz, sürücüye kullanıcı erişimi kimlik doğrulaması için akıllı kartlar kullanılabilir. "Çıkarılabilir veri sürücülerinde akıllı kart kullanılmasını iste" onay kutusunu seçerek akıllı kartla kimlik doğrulaması isteyebilirsiniz.

Not: Bu ayarlar sürücünün kilidi açılırken değil BitLocker açılırken zorlanır. BitLocker sürücünün kilidinin sürücüde bulunan herhangi bir koruyucu ile açılmasına izin verir.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcıların BitLocker ile korunan çıkarılabilir veri sürücülerine erişirken kimliklerini doğrulamak için akıllı kart kullanmalarına izin verilmez.

Bu ilke ayarını yapılandırmazsanız, BitLocker ile korunan çıkarılabilir bir sürücüye kullanıcı erişimi kimlik doğrulamasında akıllı kartlar kullanılabilir.

_*Gerekçe:*_

Bir sürücü, erişim için gerekli bilgiler elde edilerek açığa çıkartılabilir. Örneğin, şifre tahmin edilebilir, ya da otomatik olarak kilidi açılan sürücüler bilgisayar ile birlikte kaybolabilir ya da çalınabilir.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümündeki kutuyu seçili hale getiriniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\Çıkarılabilir Veri Sürücüleri\Çıkarılabilir veri sürücülerinde akıllı kart kullanımını yapılandır
_*Etki:*_

Kullanıcılar sürücüye erişmek için smart kart okuyucusuna ihtiyaç duyacaklardır. PKI altyapısı da gerekecektir.

#####1.1.1.2 Otomatik Kullan İlkeleri
**'Otomatik çalıştır özelliğini kapat'ı 'Etkin:Tüm sürücüler' yap**

_*Tanım:*_

Otomatik çalıştır özelliğini kapatır.

Otomatik çalıştır, sürücüye bir medya eklenir eklenmez sürücüden okuma yapmaya başlar. Sonuç olarak, programların kur dosyaları ve ses medyalarındaki müzik hemen başlar.

XP SP2 sürümünden önce, varsayılan olarak Otomatik çalıştır disket sürücüsü ve ağ sürücüsü gibi çıkarılabilir sürücülerde (CD-ROM sürücü dahil değil) devre dışı bırakılırdı.

XP SP2'den itibaren Otomatik çalıştır, ZIP sürücüler ve bazı USB Yığın Depolama aygıtları da dahil olmak üzere çıkarılabilir sürücülerde de etkinleştirildi.

Bu ayarı etkinleştirirseniz, CD-ROM ve çıkarılabilir medya sürücülerinde veya diğer tüm sürücülerde Otomatik Kullan özelliğini devre dışı bırakabilirsiniz.

Bu ayar diğer sürücü türlerinde Otomatik çalıştır özelliğini devre dışı bırakır. Varsayılan olarak devre dışı bırakılmış sürücülerde Otomatik çalıştır özelliğini etkinleştirmek için bu ayarı kullanamazsınız.

Not: Bu ilke hem Bilgisayar Yapılandırması hem de Kullanıcı Yapılandırması klasörlerinde görünür. Ayarlarda çakışma varsa, Bilgisayar Yapılandırması içindeki ayarlar Kullanıcı Yapılandırması içindeki ayarlardan önce gelir.

_*Gerekçe:*_

Saldırgan bu özelliği bilgisayarda bir program çalıştırarak bilgisayara ya da bilgisayar içindeki veriye zarar vermek için kullanabilir.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *Tüm sürücüler*i seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Otomatik kullan ilkeleri\Otomatik çalıştır özelliğini kapat
_*Etki:*_

Kullanıcılar çıkarılabilir sürücüdeki setup ya da kurulum dosyalarını manuel olarak çalıştırmak zorunda kalacaklardır.

#####1.1.1.3 Olay Günlüğü Hizmeti
######1.1.1.3.1 Uygulama

**'En Fazla Günlük Boyutu (KB)'nu 'Etkin:32768' yap**

_*Tanım:*_

Bu ilke ayarı, kilobayt olarak en fazla günlük dosyası boyutunu belirtir.

Bu ilke ayarını etkinleştirirseniz, günlük dosyasının en büyük boyutunu kilobayt olarak artırımlarla 1 megabayt (1024 kilobayt) ile 2 terabayt (2147483647 kilobayt) arasında bir değer olarak yapılandırabilirsiniz.

Bu ilke ayarını devre dışı bırakırsanız veya yapılandırmazsanız, günlük dosyasının en fazla boyutu, yerel yapılandırma değeri olarak ayarlanır. Bu değer, yerel yönetici tarafından günlük özellikleri iletişim kutusu kullanılarak değiştirilebilir ve varsayılan olarak 20 megabayttır.

_*Gerekçe:*_

Eğer olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *32768* seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Uygulama\En Fazla Günlük Boyutu(KB)

_*Etki:*_

Olay günlükleri dolduğu zaman, kayıt yapmayı durdurur ya da daha eski kayıtları silerek yenilerini üzerine yazar. Bu ayarı yaparak saldırganın yaptıklarının izinin silinmesinin önüne geçilmiş olur.


**'Eski olayları kullan'ı 'Devre Dışı' yap**

_*Tanım:*_

Bu ilke ayarı, günlük dosyası en fazla boyutuna eriştiğinde Olay Günlüğü davranışını denetler.

Bu ilke ayarı etkinleştirildiğinde ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar günlüğe yazılmaz ve kaybedilirler.

Bu ilke ayarı devre dışı bırakıldığında ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar eski olayların üzerine yazılır.

Not: Eski olaylar, "Dolduğunda, günlüğü otomatik olarak yedekle" ilkesi ayarına göre kullanılabilir veya kullanılamaz.

_*Gerekçe:*_

Eğer yeni olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

_*İyileştirme:*_

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Uygulama\Eski olayları kullan

_*Etki:*_

Bu ayar yapıldıktan sonra log dosyası maksimum boyutuna erişirse, yeni olaylar eski olayların üzerine yazılarak kaydedilmeye devam eder.


######1.1.1.3.2 Güvenlik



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


