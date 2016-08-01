#Genel Bakış
Bu sayfa, CIS Microsoft Windows 7 Benchmark v2.1.0 dokümanındaki konfigürasyon tavsiyelerinden bir bölümünü içermektedir.
#Tavsiyeler
##1. Bilgisayar Yapılandırması
###1.1 Yönetim Şablonları
####1.1.1 Windows Bileşenleri
#####1.1.1.1 BitLocker Drive Encryption
######1.1.1.1.1 İşletim Sistemi Sürücüleri
**'En kısa PIN uzunluğunu başlangıç için yapılandır'ı 'Etkin:7' yap**

**Tanım:**

Bu ilke ayarı bir Güvenilir Platform Modülü (TPM) başlatma PIN'i için en kısa uzunluk yapılandırmanıza izin verir. Bu ilke ayarı BitLocker'ı açtığınızda uygulanır. Başlatma PIN'inin en az 4, en çok 20 rakamlık bir uzunluğu olmalıdır.
Bu ilke ayarını etkinleştirirseniz, başlatma PIN'i ayarlanırken en az belirli bir sayıda rakam kullanılmasını isteyebilirsiniz.
Bu ilke ayarını devre dışı bırakır veya yapılandırmazsanız, kullanıcılar uzunluğu 4 ile 20 rakam arasında olan bir başlatma PIN'i yapılandırabilir.

**Gerekçe:**

Bitlocker PIN için F1-F10 tuşlarının kullanılmasını gerektirir. Bu da PIN'in her hanesi için 10 olasılık demektir. Uzun olmayan bir PIN kullanımı, saldırganın doğru PIN'i tahmin etme ihtimalini artırır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *7*'yi seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\İşletim Sistemi Sürücüleri\En kısa PIN uzunluğunu başlangıç için yapılandır

**Etki:**

Yoktur.

######1.1.1.1.2 Sabit Veri Sürücüleri
**'Sabit veri sürücüleri için parola kullanımını yapılandır'ı 'Devre Dışı' yap**

**Tanım:**

Bu ilke ayarı BitLocker ile korunan sabit veri sürücülerinde parola istenip istenmeyeceğini belirtir. Parola kullanılmasına izin vermeyi seçerseniz, parola kullanılmasını isteyebilir, parolaya karmaşıklık gereksinimleri dayatabilir ve parola için bir uzunluk alt sınırı yapılandırabilirsiniz. Karmaşıklık gereksiniminin devreye girmesi için Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Hesap İlkeleri\Parola İlkesi\ konumunda bulunan "Parola, karmaşıklık gereksinimlerini karşılamalıdır" Grup İlkesi ayarının da ayrıca etkinleştirilmesi gerekir.
        
Not: Bu ayarlar bir birimin kilidini açarken değil BitLocker'ı açarken uygulanır. BitLocker sürücünün kilidinin sürücüde bulunan koruyuculardan herhangi bir ile açılmasına izin verir.

Bu ilke ayarını etkinleştirirseniz, kullanıcılar tanımladığınız parola gereksinimlerini karşılayan bir parola yapılandırabilir. Parola kullanılmasını istemek için "Sabit veri sürücüleri için parola iste"'yi seçin. Parolanın karmaşıklığı ile ilgili gereksinimler dayatmak için "Karmaşıklık iste"'yi seçin.

"Karmaşıklık iste" seçildiğinde, parolanın karmaşıklığını doğrulamak için BitLocker açık olduğunda bir etki alanı denetleyicisine bağlantı gerekir. "Karmaşıklığa izin ver" seçildiğinde, karmaşıklığın ilkenin belirlediği kurallara uygun olduğunu doğrulamak için bir etki alanına bağlanmaya çalışılır, ancak hiçbir etki alanı bulunamazsa, karmaşıklık düzeyine bakılmaksızın parola kabul edilir ve sürücü, koruyucu olarak bu parola kullanılarak şifrelenir. "Karmaşıklığa izin verme" olarak ayarlandığında, hiçbir parola karmaşıklık doğrulaması yapılmaz.

Parolaların en az 8 karakter olması gerekir. Parolalar için daha yüksek bir uzunluk alt sınırı yapılandırmak için, istediğiniz karakter sayısını "Parola uzunluğu alt sınırı" kutusuna girin.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcının parola kullanmasına izin verilmez.

Bu ilke ayarını yapılandırmazsanız, parolalar, parola karmaşıklık gereksinimi içermeyen ve yalnızca 8 karakter gerektiren varsayılan ayarlarla desteklenir.

Not: FIPS uyumluluğu etkinleştirilirse parola kullanılamaz. Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Yerel İlkeler\Güvenlik Seçenekleri konumundaki "Sistem kriptografisi: Şifreleme, karma değerler ve imzalama için FIPS uyumlu algoritmaları kullan" ilke ayarı FIPS uyumluluğunun etkinleştirilip etkinleştirilmediğini belirtir.

**Gerekçe:**

Sözlük saldırısı kullanılarak, bir sürücünün kilidini açacak şifre elde edilebilir. Bu tip BitLocker şifreleri TPM tarafından sağlanan sözlük saldırılarına karşı korunma özelliğine sahip olmadığından, brute-force saldırılarına karşı bir mekanizma bulunmamaktadır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\Sabit Veri Sürücüleri\Sabit veri sürücüleri için parola kullanımını yapılandır

**Etki:**

BitLocker'ı konfigüre ederken şifre opsiyonu devre dışı olacaktır.

######1.1.1.1.3 Çıkarılabilir Veri Sürücüleri
**'Çıkarılabilir veri sürücülerinde akıllı kart kullanımını yapılandır'ı 'Etkin:Seçili' yap**

**Tanım:**

Bu ilke ayarı bir bilgisayardaki BitLocker ile korunan çıkarılabilir veri sürücülerine kullanıcı erişiminde kimlik doğrulama için akıllı kartlar kullanılıp kullanılamayacağını belirtmenize izin verir.

Bu ilke ayarını etkinleştirirseniz, sürücüye kullanıcı erişimi kimlik doğrulaması için akıllı kartlar kullanılabilir. "Çıkarılabilir veri sürücülerinde akıllı kart kullanılmasını iste" onay kutusunu seçerek akıllı kartla kimlik doğrulaması isteyebilirsiniz.

Not: Bu ayarlar sürücünün kilidi açılırken değil BitLocker açılırken zorlanır. BitLocker sürücünün kilidinin sürücüde bulunan herhangi bir koruyucu ile açılmasına izin verir.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcıların BitLocker ile korunan çıkarılabilir veri sürücülerine erişirken kimliklerini doğrulamak için akıllı kart kullanmalarına izin verilmez.

Bu ilke ayarını yapılandırmazsanız, BitLocker ile korunan çıkarılabilir bir sürücüye kullanıcı erişimi kimlik doğrulamasında akıllı kartlar kullanılabilir.

**Gerekçe:**

Bir sürücü, erişim için gerekli bilgiler elde edilerek açığa çıkartılabilir. Örneğin, şifre tahmin edilebilir, ya da otomatik olarak kilidi açılan sürücüler bilgisayar ile birlikte kaybolabilir ya da çalınabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümündeki kutuyu seçili hale getiriniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\BitLocker Drive Encryption\Çıkarılabilir Veri Sürücüleri\Çıkarılabilir veri sürücülerinde akıllı kart kullanımını yapılandır

**Etki:**

Kullanıcılar sürücüye erişmek için smart kart okuyucusuna ihtiyaç duyacaklardır. PKI altyapısı da gerekecektir.

#####1.1.1.2 Otomatik Kullan İlkeleri
**'Otomatik çalıştır özelliğini kapat'ı 'Etkin:Tüm sürücüler' yap**

**Tanım:**

Otomatik çalıştır özelliğini kapatır.

Otomatik çalıştır, sürücüye bir medya eklenir eklenmez sürücüden okuma yapmaya başlar. Sonuç olarak, programların kur dosyaları ve ses medyalarındaki müzik hemen başlar.

XP SP2 sürümünden önce, varsayılan olarak Otomatik çalıştır disket sürücüsü ve ağ sürücüsü gibi çıkarılabilir sürücülerde (CD-ROM sürücü dahil değil) devre dışı bırakılırdı.

XP SP2'den itibaren Otomatik çalıştır, ZIP sürücüler ve bazı USB Yığın Depolama aygıtları da dahil olmak üzere çıkarılabilir sürücülerde de etkinleştirildi.

Bu ayarı etkinleştirirseniz, CD-ROM ve çıkarılabilir medya sürücülerinde veya diğer tüm sürücülerde Otomatik Kullan özelliğini devre dışı bırakabilirsiniz.

Bu ayar diğer sürücü türlerinde Otomatik çalıştır özelliğini devre dışı bırakır. Varsayılan olarak devre dışı bırakılmış sürücülerde Otomatik çalıştır özelliğini etkinleştirmek için bu ayarı kullanamazsınız.

Not: Bu ilke hem Bilgisayar Yapılandırması hem de Kullanıcı Yapılandırması klasörlerinde görünür. Ayarlarda çakışma varsa, Bilgisayar Yapılandırması içindeki ayarlar Kullanıcı Yapılandırması içindeki ayarlardan önce gelir.

**Gerekçe:**

Saldırgan bu özelliği bilgisayarda bir program çalıştırarak bilgisayara ya da bilgisayar içindeki veriye zarar vermek için kullanabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *Tüm sürücüler*i seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Otomatik kullan ilkeleri\Otomatik çalıştır özelliğini kapat

**Etki:**

Kullanıcılar çıkarılabilir sürücüdeki setup ya da kurulum dosyalarını manuel olarak çalıştırmak zorunda kalacaklardır.

#####1.1.1.3 Olay Günlüğü Hizmeti
######1.1.1.3.1 Uygulama

**'En Fazla Günlük Boyutu (KB)'nu 'Etkin:32768' yap**

**Tanım:**

Bu ilke ayarı, kilobayt olarak en fazla günlük dosyası boyutunu belirtir.

Bu ilke ayarını etkinleştirirseniz, günlük dosyasının en büyük boyutunu kilobayt olarak artırımlarla 1 megabayt (1024 kilobayt) ile 2 terabayt (2147483647 kilobayt) arasında bir değer olarak yapılandırabilirsiniz.

Bu ilke ayarını devre dışı bırakırsanız veya yapılandırmazsanız, günlük dosyasının en fazla boyutu, yerel yapılandırma değeri olarak ayarlanır. Bu değer, yerel yönetici tarafından günlük özellikleri iletişim kutusu kullanılarak değiştirilebilir ve varsayılan olarak 20 megabayttır.

**Gerekçe:**

Eğer olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *32768* seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Uygulama\En Fazla Günlük Boyutu(KB)

**Etki:**

Olay günlükleri dolduğu zaman, kayıt yapmayı durdurur ya da daha eski kayıtları silerek yenilerini üzerine yazar. Bu ayarı yaparak saldırganın yaptıklarının izinin silinmesinin önüne geçilmiş olur.


**'Eski olayları kullan'ı 'Devre Dışı' yap**

**Tanım:**

Bu ilke ayarı, günlük dosyası en fazla boyutuna eriştiğinde Olay Günlüğü davranışını denetler.

Bu ilke ayarı etkinleştirildiğinde ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar günlüğe yazılmaz ve kaybedilirler.

Bu ilke ayarı devre dışı bırakıldığında ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar eski olayların üzerine yazılır.

Not: Eski olaylar, "Dolduğunda, günlüğü otomatik olarak yedekle" ilkesi ayarına göre kullanılabilir veya kullanılamaz.

**Gerekçe:**

Eğer yeni olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Uygulama\Eski olayları kullan

**Etki:**

Bu ayar yapıldıktan sonra log dosyası maksimum boyutuna erişirse, yeni olaylar eski olayların üzerine yazılarak kaydedilmeye devam eder.


######1.1.1.3.2 Güvenlik


**'En Fazla Günlük Boyutu (KB)'nu 'Etkin:32768' yap**

**Tanım:**

Bu ilke ayarı, kilobayt olarak en fazla günlük dosyası boyutunu belirtir.

Bu ilke ayarını etkinleştirirseniz, günlük dosyasının en büyük boyutunu kilobayt olarak artırımlarla 1 megabayt (1024 kilobayt) ile 2 terabayt (2147483647 kilobayt) arasında bir değer olarak yapılandırabilirsiniz.

Bu ilke ayarını devre dışı bırakırsanız veya yapılandırmazsanız, günlük dosyasının en fazla boyutu, yerel yapılandırma değeri olarak ayarlanır. Bu değer, yerel yönetici tarafından günlük özellikleri iletişim kutusu kullanılarak değiştirilebilir ve varsayılan olarak 20 megabayttır.

**Gerekçe:**

Eğer olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *32768* seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Güvenlik\En Fazla Günlük Boyutu(KB)

**Etki:**

Olay günlükleri dolduğu zaman, kayıt yapmayı durdurur ya da daha eski kayıtları silerek yenilerini üzerine yazar. Bu ayarı yaparak saldırganın yaptıklarının izinin silinmesinin önüne geçilmiş olur.


**'Eski olayları kullan'ı 'Devre Dışı' yap**

**Tanım:**

Bu ilke ayarı, günlük dosyası en fazla boyutuna eriştiğinde Olay Günlüğü davranışını denetler.

Bu ilke ayarı etkinleştirildiğinde ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar günlüğe yazılmaz ve kaybedilirler.

Bu ilke ayarı devre dışı bırakıldığında ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar eski olayların üzerine yazılır.

Not: Eski olaylar, "Dolduğunda, günlüğü otomatik olarak yedekle" ilkesi ayarına göre kullanılabilir veya kullanılamaz.

**Gerekçe:**

Eğer yeni olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Güvenlik\Eski olayları kullan

**Etki:**

Bu ayar yapıldıktan sonra log dosyası maksimum boyutuna erişirse, yeni olaylar eski olayların üzerine yazılarak kaydedilmeye devam eder.



######1.1.1.3.3 Sistem


**'En Fazla Günlük Boyutu (KB)'nu 'Etkin:32768' yap**

**Tanım:**

Bu ilke ayarı, kilobayt olarak en fazla günlük dosyası boyutunu belirtir.

Bu ilke ayarını etkinleştirirseniz, günlük dosyasının en büyük boyutunu kilobayt olarak artırımlarla 1 megabayt (1024 kilobayt) ile 2 terabayt (2147483647 kilobayt) arasında bir değer olarak yapılandırabilirsiniz.

Bu ilke ayarını devre dışı bırakırsanız veya yapılandırmazsanız, günlük dosyasının en fazla boyutu, yerel yapılandırma değeri olarak ayarlanır. Bu değer, yerel yönetici tarafından günlük özellikleri iletişim kutusu kullanılarak değiştirilebilir ve varsayılan olarak 20 megabayttır.

**Gerekçe:**

Eğer olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçerek *Seçenekler* bölümünde *32768* seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Sistem\En Fazla Günlük Boyutu(KB)

**Etki:**

Olay günlükleri dolduğu zaman, kayıt yapmayı durdurur ya da daha eski kayıtları silerek yenilerini üzerine yazar. Bu ayarı yaparak saldırganın yaptıklarının izinin silinmesinin önüne geçilmiş olur.


**'Eski olayları kullan'ı 'Devre Dışı' yap**

**Tanım:**

Bu ilke ayarı, günlük dosyası en fazla boyutuna eriştiğinde Olay Günlüğü davranışını denetler.

Bu ilke ayarı etkinleştirildiğinde ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar günlüğe yazılmaz ve kaybedilirler.

Bu ilke ayarı devre dışı bırakıldığında ve günlük dosyası en fazla boyutuna eriştiğinde, yeni olaylar eski olayların üzerine yazılır.

Not: Eski olaylar, "Dolduğunda, günlüğü otomatik olarak yedekle" ilkesi ayarına göre kullanılabilir veya kullanılamaz.

**Gerekçe:**

Eğer yeni olaylar kaydedilmezse sistem problemlerinin ya da kötü niyetli kullanıcıların aktivitelerinin belirlenmesi zorlaşabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Olay Günlüğü Hizmeti\Sistem\Eski olayları kullan

**Etki:**

Bu ayar yapıldıktan sonra log dosyası maksimum boyutuna erişirse, yeni olaylar eski olayların üzerine yazılarak kaydedilmeye devam eder.


#####1.1.1.4 Windows Uzak Kabuk


**'Uzak Kabuk Erişimine İzin Ver'i 'Etkin' yap**

**Tanım:**

Uzak kabuklara erişimi yapılandırır.

Bu ilke ayarını etkinleştirir ve Yanlış olarak ayarlarsanız, sunucu yeni uzak kabuk bağlantılarını reddeder.

Bu ilke ayarını devre dışı bırakırsanız veya yapılandırmazsanız, yeni uzak kabuk bağlantılarına izin verilir.

**Gerekçe:**

Etkinleştirilen her özellik bir saldırı yolunu açar, iç ağa doğru erişimi açan özellikler ise özellikle risklidir. O yüzden bu özelliği sadece güvenilir ağlarda kullanın ve mümkünse ek olarak IPsec gibi güvenlik önlemleri alın.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Windows Uzak Kabuk\Uzak Kabuk Erişimine İzin Ver

**Etki:**

Bu ayarı etkinleştirdiğinizde tüm desteklenen kabuklardan script ve emirlerin gerçekleştirilmesine izin verilir.


#####1.1.1.5 Windows Gezgini


**'Internet Explorer için Veri Yürütme Engellemesini kapat'ı 'Devre Dışı' yap**

**Tanım:**

Veri yürütme engellemesinin devre dışı bırakılması bazı eski eklenti uygulamaların Explorer'ı sonlandırmadan çalışmasını sağlar.

**Gerekçe:**

Veri Yürütme Engellemesi sistem sadece dosya saklamayı beklerken bir kodun çalıştırılmasını engelleyerek bazı saldırı çeşitlerinin bilgisayar üzerindeki risklerini azaltır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Windows Gezgini\Internet Explorer için Veri Yürütme Engellemesini kapat

**Etki:**

Bu ayarın yapılandırılması Windows Explorer'ın bazı plug-in özelliklerinin çalışmasını engelleyebilir.


#####1.1.1.6 Kimlik Bilgileri Kullanıcı Arabirimi

**'Yükseltme işleminde yönetici hesaplarını numaralandır'ı 'Devre Dışı' yap**

**Tanım:**

Varsayılan olarak, çalışan bir uygulama yükseltilmeye çalışılırken yönetici hesapları görüntülenmez. 

Bu ilke ayarını etkinleştirirseniz, makinedeki tüm yönetici hesapları görüntülenir; böylece kullanıcı bu hesaplardan birini seçerek doğru parolayı girebilir.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcıların yükseltme için her zaman kullanıcı adı ve parola yazmaları gerekir.

**Gerekçe:**

Kullanıcılar bir çok yönetici hesabının ismini görmüş olur, bu durum da yönetici hesaplarının şifrelerini kırmaya çalışan kötü niyetli kullanıcının işini biraz daha kolaylaştırmış olur.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Kimlik Bilgileri Kullanıcı Arabirimi\Yükseltme işleminde yönetici hesaplarını numaralandır

**Etki:**

Bu ayarın etkinleştirilmesi durumunda yönetici kullanıcılar kullanıcı adlarını listeden seçerek sadece şifrelerini girer. Bu ayarın devre dışı bırakılması durumunda bu kullanıcılar her zaman kullanıcı adı ve şifre girmek durumunda kalır.


#####1.1.1.7 Uzak Masaüstü Hizmetleri
######1.1.1.7.1 Uzak Masaüstü Oturumu Ana Bilgisayarı
#######1.1.1.7.1.1 Güvenlik


**'Bağlantı sağlandığında her zaman parola sor'u 'Etkin' yap**

**Tanım:**

Uzak Masaüstü Hizmetleri bağlantı sırasında istemciden her zaman parola isteyip istemediğini belirtir. 

Uzak Masaüstü Hizmetleri'nde oturum açan kullanıcılardan Uzak Masaüstü Bağlantı istemcisinde sağladıkları halde bir parola istemeye zorlamak için bu ayarı kullanabilirsiniz. 

Varsayılan olarak, Uzak Masaüstü Hizmetleri, Uzak Masaüstü Bağlantı istemcisinde bir parola girildiğinde kullanıcının kendiliğinden oturum açmasına izin verir. 

Durum Etkin olarak ayarlıysa, Uzak Masaüstü Bağlantı istemcisinde bir parola girildiğinde kullanıcı kendiliğinden Uzak Masaüstü Hizmetleri'nde oturum açamaz. Oturum açmaları için parola istenir. 

Durum Devre Dışı olarak ayarlıysa, Uzak Masaüstü Bağlantı istemcisinde bir parola girildiğinde kullanıcı her zaman kendiliğinden Uzak Masaüstü Hizmetleri'nde oturum açabilir. 

Durum Yapılandırılmadı olarak ayarlıysa, kendiliğinden oturum açma Grup İlkesi düzeyinde belirtilmez. Ancak, Uzak Masaüstü Oturumu Ana Bilgisayarı Yapılandırma aracını kullanarak bir yönetici parola istenmesini zorlayabilir. 

Bu ilke ayarını etkinleştirirseniz, makinedeki tüm yönetici hesapları görüntülenir; böylece kullanıcı bu hesaplardan birini seçerek doğru parolayı girebilir.

Bu ilke ayarını devre dışı bırakırsanız, kullanıcıların yükseltme için her zaman kullanıcı adı ve parola yazmaları gerekir.

**Gerekçe:**

Eğer Uzak Masaüstü her seferinde şifre sormazsa, kötü niyetli birisi uzak masaüstü erişimi olan birinin bilgisayarını fiziksel olarak ele geçirip şifreyi bilmesine gerek kalmadan Uzak Masaüstüne bağlanabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Uzak Masaüstü Hizmetleri\Uzak Masaüstü Oturumu Ana Bilgisayarı\Güvenlik\Bağlantı sağlandığında her zaman parola sor

**Etki:**

Bu ayarın etkinleştirilmesi durumunda yönetici kullanıcılar kullanıcı adlarını listeden seçerek sadece şifrelerini girer. Bu ayarın devre dışı bırakılması durumunda bu kullanıcılar her zaman kullanıcı adı ve şifre girmek durumunda kalır.


#######1.1.1.7.1.2 Aygıt ve Kaynak Yeniden Yönlendirmesi


**'Sürücü yeniden yönlendirmesine izin verme'yi 'Etkin' yap**

**Tanım:**

Uzak Masaüstü Hizmetleri oturumunda (sürücü yeniden yönlendirme) istemci sürücülerinin eşlenmesinin engellenip engellenmeyeceğini belirtir. 

Varsayılan olarak, bir RD Oturumu Ana Bilgisayarı sunucusu bağlantı sırasında istemci sürücülerini otomatik olarak eşler. Eşlenen sürücüler Windows Gezgini veya Bilgisayar'daki oturum klasörü ağacında *bilgisayaradı* üzerindeki *sürücüharfi*  biçiminde görünür. Bu ayarı, bu davranışı geçersiz kılmak için kullanabilirsiniz. 

Durum Etkin olarak ayarlanırsa, Uzam Masaüstü Hizmetleri oturumunda istemci sürücüsü yeniden yönlendirmesine izin verilmez. 

Durum Devre Dışı olarak ayarlanırsa, istemci sürücüsü yeniden yönlendirmesine her zaman izin verilir. 

Durum Yapılandırılmadı olarak ayarlanırsa, Grup İlkesi düzeyinde istemci sürücüsü yeniden yönlendirmesi belirtilmez. Ancak, Uzak Masaüstü Oturumu Ana Bilgisayarı Yapılandırma aracını kullanarak bir yönetici istemci sürücüsü yeniden yönlendirmesini devre dışı bırakabilir.

**Gerekçe:**

Bu yapılandırmanın yapılmaması durumunda Terminal Sunucusu oturumundaki veriler hiçbir kullanıcı etkileşimi olmadan kullanıcının bilgisayarına yönlendirilebilirdi.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Uzak Masaüstü Hizmetleri\Uzak Masaüstü Oturumu Ana Bilgisayarı\Aygıt ve Kaynak Yeniden Yönlendirilmesi\Sürücü yeniden yönlendirmesine izin verme

**Etki:**

Sürücü yeniden yönlendirmesi engellenecektir.


######1.1.1.7.2 Uzak Masaüstü Bağlantısı İstemcisi


**'Parolaların kaydedilmesine izin verme'yi 'Etkin' yap**

**Tanım:**

Parolaların, Uzak Masaüstü Bağlantısından bu bilgisayarda kaydedilip edilemeyeceğini denetler.

Bu ayarı etkinleştirirseniz, Uzak Masaüstü Bağlantısında parola kaydetme onay kutusu devre dışı bırakılır ve kullanıcılar artık parolaları kaydedemezler. Kullanıcı Uzak Masaüstü Bağlantısını kullanarak RDP dosyasını açtığında ve ayarlarını kaydettiğinde, RDP dosyasında önceden var olan tüm parolalar silinir.

Bu ayarı devre dışı bırakır veya yapılandırmazsanız, kullanıcı Uzak Masaüstü Bağlantısını kullanarak parolaları kaydedebilir.

**Gerekçe:**

Bilgisayara fiziksel erişimi sağlayan bir saldırgan, bu bilgisayarda kaydedilmiş olan şifrelere ulaşabilir, ve bu şekilde daha fazla Ana bilgisayara erişebilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\Uzak Masaüstü Hizmetleri\Uzak Masaüstü Bağlantısı İstemcisi\Parolaların kaydedilmesine izin verme

**Etki:**

Bu ayarın yapılandırılması sonrasında, Terminal Hizmetleri'nde şifreyi kaydetme checkbox'ı etkin olmayacak, böylece kullanıcılar şifrelerini kaydedemeyecektir.


#####1.1.1.8 EvGrubu

**'Bilgisayarın bir ev grubuna katılmasını önle'yi ayarla**

**Tanım:**

Varsayılan olarak kullanıcılar bilgisayarlarını bir ev grubuna veya ev ağına ekleyebilir.

Bu ilke ayarını etkinleştirirseniz, bu bilgisayardaki bir kullanıcı bu bilgisayarı bir ev grubuna ekleyemez. Bu ayar diğer ağ paylaşım özelliklerini etkilemez.

Bu ilke ayarını devre dışı bırakır veya yapılandırmazsanız, kullanıcı bu bilgisayarı bir ev grubuna ekleyebilir. Ancak etki alanına katılmış bilgisayardaki veriler ev grubu ile paylaşılmaz.

Bu ilke ayarı varsayılan olarak yapılandırılmamıştır.

Bu ilkenin devreye girmesi için bilgisayarı yeniden başlatmanız gerekir.

**Gerekçe:**

Varsayılan olarak etki alanına katılmış bilgisayarlar bir EvGrubu'na katılabilir. Etki alanına katılmış bir bilgisayardaki kaynaklar EvGrubu ile paylaşılamıyor olsa da, etki alanına katılmış bir bilgisayardan bilgiler EvGrubu'ndaki diğer bilgisayarlara sızabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. Şirketinizin veya kuruluşunuzun güvenlik ve operasyonel gereklerine uygun bir seçenek (Etkin veya Devre dışı) seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Windows Bileşenleri\EvGrubu\Bilgisayarın bir ev grubuna katılmasını önle

**Etki:**

Bu ayar Etkin yapılırsa, yazıcı gibi ortak kullanılan cihazlar, EvGrubu'nun avantajlarından ve fonksiyonelliğinden yararlanamayacaktır.

####1.1.2 Sistem
#####1.1.2.1 Güç Yönetimi
######1.1.2.1.1 Uyku Ayarları


**'Bilgisayar Uyandığında Parola İste'yi 'Etkin' yap**

**Tanım:**

Sistem uykudan devam ettiğinde kullanıcıdan parola istenip istenmeyeceğini belirtir. 

Bu ilke ayarını etkinleştirirseniz veya yapılandırmazsanız, sistem uykudan devam ettiğinde kullanıcıdan bir parola istenir. 

Bu ilke ayarını devre dışı bırakırsanız, sistem uykudan devam ettiğinde kullanıcıdan parola istenmez.

**Gerekçe:**

Bu yapılandırma yapıldıktan sonra uyku durumundaki bilgisayarı uyandıran herkes sisteme erişmek için oturum açma bilgilerini girmek durumunda kalacaktır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\Güç Yönetimi\Uyku Ayarları\Bilgisayar Uyandığında Parola İste

**Etki:**

Bu ayar Etkin yapılırsa, bilgisayar uykudan uyandığında parola isteyecektir.


#####1.1.2.2 İnternet İletişim Yönetimi
######1.1.2.2.1 İnternet İletişimi ayarları


**'HTTP üzerinde yazdırmayı kapat'ı 'Devre dışı' yap**

**Tanım:**

Bu istemciden HTTP üzerinden yazdırmaya izin verilip verilmeyeceğini belirtir.

HTTP üzerinden yazdırma, bir istemcinin Internet üzerindeki yazıcıların yanı sıra intranet üzerindeki yazıcılara da yazdırmasına izin verir.

Not: Bu ayar, Internet yazdırmasının yalnızca istemci tarafını etkiler. Bu makinenin, Internet Yazdırması sunucusu olarak davranmasını ve paylaşılan yazıcıların HTTP üzerinden kullanılabilir yapılmasını engellemez.

Bu ayarı etkinleştirirseniz, bu istemcinin HTTP üzerinden Internet yazıcılarına yazdırması engellenir.

Bu ayarı devre dışı bırakır veya yapılandırmazsanız; kullanıcılar, HTTP üzerinden Internet yazıcılarına yazdırmayı seçebilir.

Ayrıca, Bilgisayar Yapılandırması/Yönetim Şablonları/Yazıcılar içindeki "Web tabanlı yazdırma" ayarlarına bakınız.

**Gerekçe:**

Bu servis ile HTTP üzerinden göderilen veri güvenli bir şekilde taşınmamaktadır. Bu yüzden kötü niyetli kullanıcılar tarafından bu bilgiler elde edilebilir. Özellikle şirketlerde bu yüzden bu servis kullanılmamaktadır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\İnternet İletişim Yöntemi\İnternet İletişimi Ayarları\HTTP üzerinde yazdırmayı kapat

**Etki:**

Bu ayar yapılırsa, bilgisayar HTTP üzerinden internet yazıcılarına erişemeyecektir. Bu ayar sadece internet yazıcısı servisinin istemci tarafını etkilemektedir. Nasıl ayarlandıysa ayarlansın bir bilgisayar internet yazıcı sunucusu olarak çalışabilir.

#####1.1.2.3 Uzaktan Yordam Çağrısı


**'RPC Bitiş Noktası Eşleyicisi İstemci Kimlik Doğrulaması'nı 'Etkin' yap**

**Tanım:**

Bu ayarın etkinleştirilmesi, bitiş noktasının çözümlenmesi gereken RPC çağrısı kimlik doğrulama bilgileri içerdiği sürece, Bitiş Noktası Eşleyicisi Hizmeti'yle iletişim kurması gereken RPC İstemcilerini kimlik doğrulama yapmaya yönlendirir.

Bu ayarın devre dışı bırakılması, Bitiş Noktası Eşleyicisi Hizmeti'yle iletişim kurması gereken RPC İstemcilerinin kimlik doğrulaması yapamamasına neden olur. Windows NT4 (tüm hizmet paketleri) çalıştıran makinelerde Bitiş Noktası Eşleyicisi Hizmeti, bu şekilde sağlanan kimlik doğrulama bilgilerini işleyemez. Bunun anlamı, bir istemci makinede bu ayarın etkinleştirilmesinin, bitiş noktası çözümlemesi gerektiğinde söz konusu istemcinin RPC kullanarak Windows NT4 sunucusuyla iletişim kurmasını engelleyeceğidir.

Varsayılan olarak, RPC İstemcileri sunucunun bitiş noktasını isterken, RPC Sunucu Bitiş Noktası Eşleyicisi Hizmeti'yle iletişim kurmak için kimlik doğrulaması kullanmazlar.

Not: Bu ilke, sistem yeniden başlatılıncaya kadar uygulanmaz. 

**Gerekçe:**

RPC servislerine anonim erişim, yetkisi olmayan kullanıcılara bilgi aktarımına sebep olabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\Uzaktan Yordam Çağrısı\RPC Bitiş Noktası Eşleyicisi İstemci Kimlik Doğrulaması

**Etki:**

RPC kullanıcıları ilgili RPC servisi ile iletişime geçmeden önce kimlik doğrulamaya zorlanacaktır. Bu da RPC'ye anonim erişimin mümkün olmaması demektir.


#####1.1.2.4 Uzaktan Yardım


**'Uzaktan Yardım Sunma'yı 'Devre dışı' yap**

**Tanım:**

Bu ilke ayarı, bu bilgisayarda İstenmeyen Uzaktan Yardım'ı (Uzaktan Yardım Öner) etkinleştirmenize veya devre dışı bırakmanıza olanak tanır.

Bu ilkeyi etkinleştirirseniz, bu bilgisayardaki kullanıcılar İstenmeyen Uzaktan Yardım'ı (Uzaktan Yardım Öner) kullanarak şirketlerinin teknik destek personelinden yardım alabilir.

Bu ilkeyi devre dışı bırakırsanız, bu bilgisayardaki kullanıcılar İstenmeyen Uzaktan Yardım'ı (Uzaktan Yardım Öner) kullanarak şirketlerinin teknik destek personelinden yardım alamaz.

Bu ilkeyi yapılandırmazsanız, bu bilgisayardaki kullanıcılar İstenmeyen Uzaktan Yardım'ı (Uzaktan Yardım Öner) kullanarak şirketlerinin teknik destek personelinden yardım alamaz.

Bu ilkeyi etkinleştirirseniz, yardım edenlerin Uzaktan Yardım sağlamak kullanabileceği iki yol vardır: "Yardımcılar yalnızca bilgisayarı görüntülesin" veya "Yardımcılar bilgisayarı uzaktan yönetsin". Bu ilke ayarını yapılandırdığınızda, uzaktan yardım sunmasına izin verilen kullanıcı veya kullanıcı grubu listesini de belirtirsiniz.

Yardımcılar listesini yapılandırmak için "Göster"i tıklatın. Açılan pencerede, yardımcıların adlarını girebilirsiniz. Her kullanıcıyı veya grubu tek tek ekleyin. Yardımcı kullanıcı veya kullanıcı gruplarının adını girerken aşağıdaki biçimi kullanın:

*Etki Alanı Adı* \ *Kullanıcı Adı* veya

*Etki Alanı Adı* \ *Grup Adı*

Bu ilkeyi etkinleştirirseniz, Uzaktan Yardım iletişimlerine izin vermek üzere güvenlik duvarı özel durumlarını da etkinleştirmelisiniz. İstenmeyen Uzaktan Yardım (Uzaktan Yardım Öner) için gereken güvenlik duvarı özel durumları çalıştırdığınız Windows sürümüne bağlıdır.


**Gerekçe:**

Kullanıcı kötü niyetli biri tarafından kandırılarak Uzaktan Yardım servisi başlatabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\Uzaktan Yardım\Uzaktan Yardım Sunma

**Etki:**

Yardım masası, destek personeli vs. proaktif bir şekilde Uzaktan Yardım öneremeyeceklerdir. Ancak kullanıcı isterse Uzaktan Yardım servisi isteyebilir.


#####1.1.2.5 Grup İlkesi


**'Kayıt defteri ilkesini işleme'yi 'Etkin' yap**

**Tanım:**

Kayıt defteri ilkelerinin ne zaman güncelleştirileceğini belirler.

Bu ayar, Yönetim Şablonları klasöründeki tüm ilkeleri ve kayıt defterinde değerler saklayan diğer ilkeleri etkiler.

Bu ayar, kayıt defteri ilkesini yürüten programın, yüklendiğinde belirlediği özel ayarları geçersiz kılar.

Bu ayarı etkinleştirirseniz, seçenekleri değiştirmek için sağlanan denetim kutularını kullanabilirsiniz. Bu ayarı devre dışı bırakır ya da yapılandırmazsanız, sistem üzerinde hiçbir etkisi olmaz.

"Dönemsel arka plan işleme sırasında uygulama" seçeneği sistemin etkilenen ilkeleri bilgisayar kullanımdayken arka planda güncelleştirmesini engeller. Arka plan güncelleştirmeleri devre dışı bırakıldığında, ilke değişiklikleri kullanıcı yeniden oturum açıncaya veya sistem yeniden başlatılıncaya kadar etkili olmaz.

"Grup İlkesi nesneleri değişmemişse bile işle" seçeneği, ilkeleri değişmemiş olsalar bile güncelleştirir ve yeniden uygular. Birçok ilke uygulaması, yalnızca değiştiklerinde güncelleştirildiklerini belirtir. Ancak, değişmeyen ilkeleri güncelleştirmek isteyebilirsiniz (kullanıcının bir ayarı değiştirmesi durumunda istenen ayarı yeniden uygulamak gibi).

**Gerekçe:**

Yetkisiz yapılan yerel değişiklikler var ise bunun Grup İlkeleri ile değiştirilmesini sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\Grup İlkesi\Kayıt defteri ilkesini işleme

**Etki:**

Grup ilkeleri her değiştiğinde ilgili bilgisayarda da güncellenecektir. Bu da performansa küçük de olsa bir etkide bulunabilir.



#####1.1.2.6 Oturum Açma


**'Bir kez çalıştır listesini işletme'yi 'Devre dışı' yap**

**Tanım:**

Özelleştirilmiş bir defa çalıştırma listelerini göz ardı eder.

Sistemin sonraki başlamasında (daha sonra değil), otomatik olarak başlatılan ek program ve belgelerin özelleştirilmiş listesini oluşturabilirsiniz.  Bu programlar sistemin başlattığı standart program ve hizmetler listesine eklenir.

Bu ayarı etkinleştirirseniz, sistem bir defa çalıştırma listesini göz ardı eder.

Bu ayarı devre dışı bırakır ya da yapılandırmazsanız, sistem bir defa çalıştırma listesindeki programları çalıştırır.

Bu ayar Bilgisayar Yapılandırması ve Kullanıcı Yapılandırması klasörlerinde görüntüleniyor. Her iki ayar yapılandırılırsa, Bilgisayar Yapılandırması ayarı Kullanıcı Yapılandırması üzerine çıkar.

Not: Özelleştirilmiş bir defa çalıştırma listeleri kayıt defterinin HKEY_LOCAL_MACHINE\Software\Microsoft\Windows\CurrentVersion\RunOnce bölümünde depolanır.

Ayrıca bkz. "Bilinen çalıştırma listesini işletme" ayarı.

**Gerekçe:**

Kötü niyetli kullanıcı bir kez çalıştır listesini kullanarak bir program çalıştırabilir ve diğer Windows istemcilerinin güvenliğini tehlikeye düşürebilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Devre dışı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Yönetim Şablonları\Sistem\Oturum Açma\Bir kez çalıştır listesini işletme

**Etki:**

Bu konfigürasyon bazı programların (Internet Explorer gibi) düzgün çalışmasını engelleyebilir.



###1.2 Windows Ayarları
####1.2.1 Güvenlik Ayarları
#####1.2.1.1 Yerel İlkeler
######1.2.1.1.1 Güvenlik seçenekleri


**'Kullanıcı Hesabı Denetimi: Uygulama yüklemelerini algıla ve yükseltme isteminde bulun'u 'Etkin' yap**

**Tanım:**

Kullanıcı Hesabı Denetimi: Uygulama yüklemelerini algıla ve yükseltme isteminde bulun

Bu ilke ayarı bilgisayar için uygulama yüklemesini algılama davranışını denetler.

Seçenekler şunlardır:

• Etkin: (Ev için varsayılan) Ayrıcalık yükseltmesi gerektiren bir uygulama yüklemesi algılandığında, kullanıcıdan bir yönetim kullanıcı adı ve parolası girmesi istenir. Kullanıcı geçerli kimlik bilgilerini girerse, işlem uygun ayrıcalıkla devam eder.

• Devre Dışı: (Kuruluş için varsayılan) Uygulama yüklemesi paketleri algılanmaz ve yükseltme istenmez. Standart kullanıcı masaüstleri çalıştıran ve Grup İlkesi Yazılım Yüklemesi veya Sistem Yönetim Sunucusu (SMS) gibi temsilcili yükleme teknolojilerini kullanan kuruluşların bu ilkeyi devre dışı bırakması gerekir. Bu durumda, yükleyici algılaması gereksizdir.

**Gerekçe:**

Kötü niyetli bir yazılım çalıştırılmaya izin verildikten sonra kendi kendini kurmaya çalışabilir. Bu ayar bunun kullanıcı tarafından fark edilmesini sağlayacaktır.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Güvenlik Seçenekleri\Yerel İlkeler\Güvenlik Seçenekleri\Kullanıcı Hesabı Denetimi: Uygulama yüklemelerini algıla ve yükseltme isteminde bulun

**Etki:**

Kullanıcıların bir program yüklemek için yönetici şifrelerini bilmeleri gerekecektir.


######1.2.1.1.2 Kullanıcı Hakları Ataması



**'Uzak Masaüstü Hizmetleri üzerinden oturum açmaya izin ver'i ayarla**

**Tanım:**

Bu güvenlik ayarı, hangi kullanıcıların veya grupların Uzak Masaüstü Hizmetleri istemcisi olarak oturum açma izni olduğunu belirler.

Varsayılan:

İş istasyonlarında ve sunucularda: Administrators, Remote Desktop Users.
Etki alanı denetleyicilerinde: Administrators.

Önemli

Service Pack 2 ile güncelleştirilmemiş Windows 2000 bilgisayarları üzerinde bu ayarın bir etkisi olmaz.

**Gerekçe:**

Varsayılan durumda her hesap Terminal Hizmetleri üzerinden bilgisayarın uzak konsoluna bağlanabilir. Eğer bu kullanıcı hakkını sadece bilgisayarın konsoluna bağlanması gereken kullanıcılara atamazsanız, yetkisiz kullanıcılar bilgisayar üzerinde kötü niyetli yazılımlar çalıştırabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili kullanıcıları/grupları buraya ekleyiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Kullanıcı hakları ataması\Uzak Masaüstü Hizmetleri üzerinden oturum açmaya izin ver

**Etki:**

Tüm gerekli kullanıcıların/grupların bu yetkiye sahip olduğuna emin olmak gerekir.

#####1.2.1.2 Gelişmiş Denetim İlkesi Yapılandırması
######1.2.1.2.1 Denetim İlkeleri
#######1.2.1.2.1.1 Sistem



**'Sistem Bütünlüğünü Denetle'yi 'Başarı ve Hata' yap**

**Tanım:**

Bu ilke ayarı, güvenlik alt sisteminin bütünlüğünü ihlal eden aşağıdaki gibi olayları denetlemenize olanak tanır:
	Denetim sistemindeki bir sorundan dolayı olay günlüğüne yazılamayan olaylar.
	İstemci adresi alanına/alanından yanıtlama, okuma veya yazma yoluyla bir istemcinin özelliklerini alma girişimi sırasında geçerli olmayan bir yerel yordam çağrısı (LPC) bağlantı noktası kullanan işlem.
	Sistem bütünlüğüne zarar veren bir Uzak Yordam Çağrısı (RPC) algılanması.
	Kod Bütünlüğü tarafından belirlendiği şekliyle geçerli olmayan bir yürütülebilir dosya karma değerinin algılanması.
	Sistem bütünlüğüne zarar veren şifreleme işlemleri.

**Gerekçe:**

Bu ayarın yapılması, bir güvenlik olayı olduğu zaman neler olduğunun incelenebilmesini sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Sistem\Sistem Bütünlüğünü Denetle

**Etki:**

Eğer bu ayar yapılmazsa, güvenlik ile ilgili olaylar belirlenemeyebilir ya da elde yeterince delil olmayabilir.



#######1.2.1.2.1.2 Nesne Erişimi



**'Diğer Nesne Erişim Olaylarını Denetle'yi 'Denetleme' yap**

**Tanım:**

Diğer Nesne Erişim Olayları 

Bu ilke ayarı, görev zamanlayıcı işlerinin veya COM+ nesnelerinin yönetimi tarafından oluşturulan olayları denetlemenize olanak tanır. 
Zamanlayıcı işleri için denetlenen olaylar:
	Oluşturulan iş.
	Silinen iş.
	Etkinleştirilen iş.
	Devre dışı bırakılan iş.
	Güncelleştirilen iş.
COM+ nesneleri için denetlenen olaylar:
	Eklenen katalog nesnesi
	Güncelleştirilen katalog nesnesi
	Silinen katalog nesnesi


**Gerekçe:**

Bu ayarın etkin yapılması, bir güvenlik olayı olduğu zaman neler olduğunun incelenebilmesini sağlar. Ancak, tüm olayların kaydının tutulması da büyük boyutlu harddiskler gerektirecek ve sistem performansını etkileyecektir. Ayrıca, kötü niyetli bir kullanıcı milyonlarca hata olayı oluşturup güvenlik kaydını doldurarak bilgisayarın kilitlenmesini sağlayabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Denetim yok* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Nesne Erişimi\Diğer Nesne Erişim Olaylarını Denetle

**Etki:**

Bu ayar yapılırsa, güvenlik ile ilgili bazı olaylar belirlenemeyebilir ya da elde yeterince delil olmayabilir. Şirket politikalarına göre bu ayarın yapılıp yapılmayacağı belirlenebilir.



#######1.2.1.2.1.3 Oturum Açma/Kapatma



**'Oturum Açı Denetle'yi 'Başarı ve Hata' yap**

**Tanım:**

Bu ilke ayarı bilgisayarda kullanıcı hesabı oturum açma girişimleri tarafından oluşturulan olayları denetlemenize olanak tanır. 
Bu alt kategorideki olaylar oturum oluşturmayla ilgilidir ve erişilmiş olan bilgisayarda gerçekleşir. Etkileşimli oturum açma için, güvenlik denetim olayı kullanıcı hesabının oturum açtığı bilgisayarda oluşturulur. Ağdaki paylaşılan klasörlere erişim gibi bir ağ oturumunda güvenlik denetimi olayı, kaynağı barındıran bilgisayarda oluşturulur. Aşağıdaki olaylar oluşturulur:
	Başarılı oturum açma girişimleri
	Başarısız oturum açma girişimleri
	Açık kimlik bilgilerinin kullanıldığı oturum açma girişimleri. Bu olay, işlem hesabı kimlik bilgilerini açık bir şekilde belirterek bu hesapta oturum açma girişiminde bulunduğunda oluşturulur. Bu durum en yaygın olarak, zamanlanan görevler gibi toplu oturum açma yapılandırmalarında veya RUNAS komutu kullanıldığında ortaya çıkar.
	Güvenlik tanımlayıcılarına (SID) filtre uygulanması ve oturum açma izni verilmemesi 


**Gerekçe:**

Bu ayarın etkin yapılması, kötü niyetli bir kullanıcının oturum açma girişimlerinin denetlenebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneklerini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Oturum Açma/Kapatma\Oturum Açı Denetle

**Etki:**

Bu ayar yapılırsa, ilgili kaydın çok büyük yer tutması durumunda bilgisayar performansında hafif bir düşüş yaşanabilir.


#######1.2.1.2.1.4 DS Erişimi




**'Dizin Hizmeti Erişimini Denetle'yi 'Denetim yok' yap**

**Tanım:**

Dizin Hizmeti Erişimi

Bu ilke ayarı, Active Directory Etki Alanı Hizmetleri (AD DS) nesnesine erişildiğinde oluşturulan olayları denetlemenize olanak tanır. 

Yalnızca eşleşen sistem erişim denetim listesi (SACL) bulunan AD DS nesneleri günlüğe kaydedilir.

Bu alt kategorideki olaylar, Windows'un önceki sürümlerinde kullanılabilen Dizin Hizmeti Erişimi olaylarına benzer.

Hacim: Etki alanı denetleyicilerinde Yüksek. İstemci bilgisayarlarında Yok.

İstemci sürümlerinde varsayılan: Denetim Yok.

Sunucu sürümlerinde varsayılan: Başarılı.

**Gerekçe:**

Bu ayarın yapılmaması, daha önceki denetleme adımlarında da olduğu gibi kötü niyetli girişimlerin denetlenebilmesine olanak sağlar. Ancak, diğer denetleme yapılandırmalarında da olduğu gibi, bu kayıtlar şiştiği zaman sistem performansını olumsuz yönde etkileyebilir. Kötü niyetli bir kullanıcı bu kayıtları şişirecek hamlelerde bulunabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Denetim yok* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\DS Erişimi\Dizin Hizmeti Erişimini Denetle

**Etki:**

Bu ayar yapılırsa, bazı güvenlik tehditlerinin kaydı oluşturulmayabilir.



#######1.2.1.2.1.5 Ayrıntılı İzleme




**'İşlem Oluşturmayı Denetle'yi 'Başarı' yap**

**Tanım:**

Bu ilke ayarı, işlem oluşturulduğunda veya başlatıldığında oluşturulan olayları denetlemenize olanak tanır. İşlemi oluşturan uygulamanın veya kullanıcının adı da denetlenir.

Bu ilke ayarını yapılandırırsanız, işlem oluşturulduğunda bir denetim olayı oluşturulur. Başarı denetimleri başarılı girişimleri, Hata denetimleri de başarısız girişimleri kaydeder.
Bu ilke ayarını yapılandırmazsanız, işlem oluşturulduğunda hiçbir denetim olayı oluşturulmaz.

Hacim: Bilgisayarın nasıl kullanıldığına bağlıdır. 


**Gerekçe:**

Bu ayarın yapılması, diğer denetleme yapılandırmalarında olduğu gibi bilgisayarda oluşturulan işlemlerin denetlenebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Ayrıntılı İzleme\İşlem Oluşturmayı Denetle

**Etki:**

Bu ayar yapılırsa, ilgili kaydın çok büyük yer tutması durumunda bilgisayar performansında hafif bir düşüş yaşanabilir.



#######1.2.1.2.1.6 İlke Değişimi




**'İlke Değişimini Denetle'yi 'Başarı' ve 'Hata' yap**

**Tanım:**

Bu ilke ayarı, güvenlik denetim ilkesi ayarlarında yapılan aşağıdaki gibi değişiklikleri denetlemenize olanak tanır:

	* Denetim İlkesi nesnesindeki ayarlara ilişkin izinler ve denetim ayarları

	* Sistem denetim ilkesinde yapılan değişiklikler.

	* Güvenlik olayı kaynaklarının kaydı.

	* Güvenlik olayı kaynaklarının kaydının silinmesi.

	* Kullanıcı başına denetim ayarlarında yapılan değişiklikler.

	* CrashOnAuditFail değerinde yapılan değişiklikler.

	* Dosya sistemi veya kayıt defteri nesnesinde yapılan sistem erişim denetim listesi değişiklikleri.

	* Özel Gruplar listesinde yapılan değişiklikler.

Not: Sistem erişim denetim listesi (SACL) değişiklik denetimi, bir nesnenin SACL'si değiştiğinde ve ilke değişikliği kategorisi etkinleştirildiğinde gerçekleştirilir. Kısıtlı erişim denetim listesi (DACL) ve sahip değişiklikleri, nesne erişim denetimi etkinleştirildiğinde ve nesnenin SACL'si DACL/Sahip değişikliğini denetlemek üzere yapılandırıldığında denetlenir.

Bu ilke ayarını yapılandırırsanız, uzak RPC bağlantısı girişiminde bulunulduğunda bir denetim olayı oluşturulur. Başarı denetimleri başarılı girişimleri, Hata denetimleri de başarısız girişimleri kaydeder.
Bu ilke ayarını yapılandırmazsanız, uzak RPC bağlantısı girişimlerinde hiçbir denetim olayı oluşturulmaz.

**Gerekçe:**

Bu ayarın yapılması, denetleme ilkelerinin değiştirilip değiştirilmediğinin ya da değiştirilmeye çalışıldığının görülebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\İlke Değişimi\İlke Değişimini Denetle

**Etki:**

Bu ayar yapılırsa, ilgili kaydın çok büyük yer tutması durumunda bilgisayar performansında hafif bir düşüş yaşanabilir.



#######1.2.1.2.1.7 Hesap Yönetimi




**'Kullanıcı Hesabı Yönetimini Denetle'yi 'Başarı' ve 'Hata' yap**

**Tanım:**

Bu ilke ayarı kullanıcı hesaplarındaki değişiklikleri denetlemenize olanak tanır. Olaylar şunlardır:
	Kullanıcı hesabının oluşturulması, değiştirilmesi, silinmesi; yeniden adlandırılması, devre dışı bırakılması, kilitlenmesi veya kilidinin açılması.
	Kullanıcı hesabı parolasının ayarlanması veya değiştirilmesi.
	Kullanıcı hesabının SID Geçmişi'ne güvenlik tanımlayıcısı (SID) eklenmesi.
	Dizin Hizmetleri Geri Yükleme Modu parolasının yapılandırılması.
	Yönetici yetkilerine sahip kullanıcı hesapları izinlerinin değiştirilmesi.
	Kimlik Bilgisi Yöneticisi kimlik bilgilerinin yedeklenmesi veya geri 
yüklenmesi.

Bu ilke ayarını yapılandırırsanız, kullanıcı hesabını değiştirme girişiminde bulunulduğunda bir denetim olayı oluşturulur. Başarı denetimleri başarılı girişimleri, Hata denetimleri de başarısız girişimleri kaydeder. Bu ilke ayarını yapılandırmazsanız, kullanıcı hesabı değişikliklerinde hiçbir denetim olayı oluşturulmaz.

Hacim: Düşük.

Varsayılan: Başarılı.

**Gerekçe:**

Bu ayarın yapılması, bir kullanıcı hesabının değiştirilmeye çalışıldığının görülebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Hesap Yönetimi\İlke Değişimini Denetle

**Etki:**

Bu ayar yapılırsa, sadece başarılı değil başarısız girişimler de kaydedilecektir. Bilgisayar performansı olumsuz etkilenebilir.



#######1.2.1.2.1.8 Hesap Oturum Açma


**'Kimlik Bilgisi Doğrulamayı Denetle'yi 'Başarı' ve 'Hata' yap**

**Tanım:**

Bu ilke ayarı, kullanıcı hesabı oturum açma kimlik bilgileri üzerinde yapılan doğrulama sınamalarıyla oluşturulan olayları denetlemenize olanak tanır.

Bu alt kategorideki olaylar yalnızca bilgisayarın bu kimlik bilgileri üzerinde yetkisi olduğunda gerçekleşir. Etki alanı hesaplarında, etki alanı denetleyicisi yetkilidir. Yerel hesaplarda, yerel bilgisayar yetkilidir.

Hacim: Etki alanı denetleyicilerinde Yüksek.

İstemci sürümlerinde varsayılan: Denetim Yok.

Sunucu sürümlerinde varsayılan: Başarılı.

**Gerekçe:**

Bu ayarın yapılması, oturum açma kimlik bilgileri üzerinde yapılan doğrulama sınamalarının görülebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Hesap Oturumu Açma\Kimlik Bilgisi Doğrulamayı Denetle

**Etki:**

Bu ayar yapılırsa, sadece başarılı değil başarısız sınamalar da kaydedilecektir. Bilgisayar performansı olumsuz etkilenebilir.



#######1.2.1.2.1.9 Ayrıcalık Kullanımı



**'Hassas Ayrıcalık Kullanımını Denetle'yi 'Başarı' ve 'Hata' yap**

**Tanım:**

Bu ilke ayarı, aşağıdaki gibi hassas ayrıcalıklar (kullanıcı hakları) kullanıldığında oluşturulan olayları denetlemenize olanak tanır:

* Ayrıcalıklı bir hizmetin çağrılması.
	
* Aşağıdaki ayrıcalıklardan birinin çağrılması:
		
  - İşletim sisteminin parçası gibi davranma.

  - Dosyaları ve dizinleri yedekleme.

  - Belirteç nesnesi oluşturma.

  - Programların hatalarını ayıklama.

  - Bilgisayar ve kullanıcı hesaplarına temsilci seçilmek üzere güvenilmesini sağlama.

  - Güvenlik denetimleri oluşturma.

  - Kimlik doğrulamasından sonra istemcinin özelliklerini alma.

  - Aygıt sürücülerini yükleme ve kaldırma.

  - Denetim ve güvenlik günlüğünü yönetme.

  - Üretici yazılımı ortam değerlerini değiştirme.

  - İşlem düzeyi belirtecini değiştirme.

  - Dosyaları ve dizinleri geri yükleme.

  - Dosyaların ve diğer nesnelerin sahipliğini alma.

Bu ilke ayarını yapılandırırsanız, hassas ayrıcalık isteklerinde bulunulduğunda bir denetim olayı oluşturulur. Başarı denetimleri başarılı istekleri, Hata denetimleri de başarısız istekleri kaydeder.

Bu ilke ayarını yapılandırmazsanız, hassas ayrıcalık isteklerinde bulunulduğunda hiçbir denetim olayı oluşturulmaz.

Hacim: Yüksek.

**Gerekçe:**

Bu ayarın yapılması, hassas ayrıcalık isteklerinde bulunanların ve bulunmaya çalışanların görülebilmesine olanak sağlar.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Başarı* ve *Hata* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Denetim İlkesi Yapılandırması\Sistem denetim ilkeleri\Ayrıcalık Kullanımı\Hassas Ayrıcalık Kullanımını Denetle

**Etki:**

Bu ayar yapılırsa, başarılı ve başarısız girişimler kaydedilecektir. Bilgisayar performansı olumsuz etkilenebilir.




#####1.2.1.3 Gelişmiş Güvenlik ile birlikte Windows Güvenlik Duvarı
######1.2.1.3.1 Gelişmiş Güvenlik Özellikli Windows Güvenlik Duvarı
#######1.2.1.3.1.1 Windows Güvenlik Duvarı Özellikleri
########1.2.1.3.1.1.1 Özel Profil



**'Windows Güvenlik Duvarı Özellikleri: Özel Profil: Tek noktaya yayın yanıtına izin ver'i 'Hayır' yap**

**Tanım:**

Çok noktaya yayın veya yayın ağ trafiği için tek noktaya yayın yanıtına izin verir.

**Gerekçe:**

Bir saldırgan unicast veya multicast mesajlarına zararlı içerik ile cevap verebilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili ayarda *Hayır* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Güvenlik ile birlikte Windows Güvenlik Duvarı\Gelişmiş Güvenlik Özellikli Windows Güvenlik Duvarı\Windows Güvenlik Duvarı Özellikleri\Özel Profil\Ayarlar\Tek noktaya yayın yanıtına izin ver

**Etki:**

Bu ayar yapılırsa, Windows Güvenlik Duvarı tüm unicast yanıtları engelleyecektir.



########1.2.1.3.1.1.2 Ortak Profil




**'Windows Güvenlik Duvarı Özellikleri: Ortak Profil: Gelen bağlantılar'ı 'Engelle' yap**

**Tanım:**

Windows Firewall'un herhangi bir kural ile eşleşmeyen bir gelen bağlantıyı ne yapacağını ayarlar.Varsayılan olarak bu bağlantılar (eğer bu bağlantıya özel bir kural yok ise) bloke edilir.

**Gerekçe:**

Bu yapılandırma yapılmazsa, bir saldırgan ağ servislerindeki zayıflıkları kullanarak daha kolay bir şekilde uzaktan bu bilgisayara erişebilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili ayarda *Engelle (Varsayılan)* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Güvenlik ile birlikte Windows Güvenlik Duvarı\Gelişmiş Güvenlik Özellikli Windows Güvenlik Duvarı\Windows Güvenlik Duvarı Özellikleri\Ortak Profil\Durum\Gelen bağlantılar

**Etki:**

Bu ayar zaten varsayılan ayardır. Windows Güvenlik Duvarı tanınmayan gelen bağlantıları engelleyecektir.


########1.2.1.3.1.1.3 Etki Alanı Profili



**'Windows Güvenlik Duvarı Özellikleri: Etki Alanı Profil: Güvenlik duvarı durumu'nu 'Açık (önerilen)' yap**

**Tanım:**

Windows Firewall'un bu etki alanı profili için çalışıp çalışmayacağı belirtilir.

**Gerekçe:**

Bu yapılandırma yapılmazsa, bir saldırgan ağ servislerindeki zayıflıkları kullanarak daha kolay bir şekilde bu bilgisayara erişebilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili ayarda *Açık (önerilen)* seçeneğini seçiniz.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Gelişmiş Güvenlik ile birlikte Windows Güvenlik Duvarı\Gelişmiş Güvenlik Özellikli Windows Güvenlik Duvarı\Windows Güvenlik Duvarı Özellikleri\Etki Alanı Profil\Durum\Güvenlik duvarı durumu

**Etki:**

Bu ayar zaten varsayılan ayardır. Windows Güvenlik Duvarı bu etki alanı profili için çalışır durumda olacaktır.


#####1.2.1.4 Hesap İlkeleri
######1.2.1.4.1 Hesap Kilitleme İlkesi

**'Hesap Kilitleme Süresi'ni '15 (ya da daha büyük)' yap**

**Tanım:**

Bu güvenlik ayarı, kilitlenmiş bir hesabın otomatik olarak kilidi açılmazdan önce kilitli kalacağı süreyi dakika cinsinden saptar. Kullanılabilir aralık 0 - 99.999 dakika arasıdır. Hesap kilitleme süresini 0 olarak ayarlarsanız, yönetici açıkça kilidini açana kadar hesap kilitli kalır.

Bir hesap kilitleme eşiği tanımlanırsa, hesap kilitleme süresi sıfırlama süresine eşit veya ondan büyük olmalıdır.

Varsayılan: Yoktur, çünkü bu ilke ayarının yalnızca bir Hesap kilitleme eşik değeri belirtilmişse anlamı vardır.

**Gerekçe:**

Bu yapılandırma yapılmazsa, bir saldırgan sürekli oturum açmaya çalışarak bir DoS saldırısı yapabilir. Ya da sözlük saldırısı gibi tekniklerle parola elde etmeye çalışabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili ayarı *15* ya da daha fazla bir değere ayarlayınız.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Hesap Kilitleme İlkesi\Hesap Kilitleme Süresi

**Etki:**

Bu ayarı *0* yaparak sadece yöneticinin gelerek o bilgisayarın kilidini açması sağlanabilir. Ancak başta çok mantıklı gibi görünen bu önlem, uzun dönemde yardım masasının çok yorulmasına neden olabilir.



######1.2.1.4.2 Parola İlkesi

**'En Kısa Parola Uzunluğu'nu '14' yap**

**Tanım:**

Bu güvenlik ayarı, bir kullanıcı hesabı parolasının içerebileceği en az karakter sayısını saptar. 1 - 14 karakter arası bir değer ayarlayabilirsiniz; karakter sayısını 0 olarak ayarlayarak da parolanın hiç gerekmemesini sağlayabilirsiniz.

Varsayılan:

**Etki alanı denetleyicilerinde 7.
**Tek başına sunucularda 0.

Not: Varsayılan olarak, üye bilgisayarlar kendi etki alanı denetleyicilerinin yapılandırmasına uyar.

**Gerekçe:**

Uzun parola kullanımı kaba kuvvet saldırılarını veya sözlük saldırılarını kesin bir biçimde engellemese de bu saldırıların başarı ihtimallerini düşürecektir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. İlgili ayarı *14*e ayarlayınız.

Bilgisayar Yapılandırması\Windows Ayarları\Güvenlik Ayarları\Parola İlkesi\En kısa parola uzunluğu

**Etki:**

Çok uzun parola gereksinimleri, insanların bu parolaları hatırlaması zor olacağı için bu parolaları bir yere yazma veya unutma ihtimallerini artırmaktadır. Bu nedenle minimum uzunluk ne çok kısa ne de çok uzun olmalıdır.

##2. Kullanıcı Yapılandırması
###2.1 Yönetim Şablonları
####2.1.1 Windows Bileşenleri
#####2.1.1.1 Ek Yöneticisi


**'Ekleri açarken virüsten koruma programlarını bilgilendir'i 'Etkin' yap**

**Tanım:**

Bu ilke ayarı, kayıtlı virüsten koruma programlarını bilgilendirme davranışını yönetmenize izin verir. Birden çok program kayıtlı ise, tümü bilgilendirilir. Kayıtlı virüsten koruma programı, dosyalar bilgisayarın e-posta sunucusuna geldiğinde erişim sırasında denetim ve dosya taraması gerçekleştiriyorsa, ilerideki çağrılar gereksiz olur. 

Bu ilkeyi etkinleştirirseniz, Windows kullanıcı dosya ekini açtığında, kayıtlı virüsten korunma programına dosyayı taramasını söyler. Virüsten koruma programı başarısız olursa, ekin açılması engellenir.

Bu ilkeyi devre dışı bırakırsanız, Windows dosya ekleri açıldığında, kayıtlı virüsten koruma programını çağırmaz.

Bu ilkeyi yapılandırmazsanız, Windows dosya ekleri açıldığında, kayıtlı virüsten koruma programını çağırmaz.

**Gerekçe:**

Erişim sırasında antivirüs programları eklentiyi taramazsa daha sonra bu dosyayı tarayacak fırsatı bulamadan dosya içerisindeki kötü niyetli yazılım vs. aktive olabilir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Kullanıcı Yapılandırması\Windows Bileşenleri\Ek Yöneticisi\Ekleri açarken virüsten koruma programlarını bilgilendir

**Etki:**

Bu ayar yapılandırıldığında, tüm indirilen dosyalar ve tüm e-mail eklentileri antivirüs tarafından taranacaktır.


####2.1.2 Denetim Masası
#####2.1.2.1 Kişiselleştirme
**'Ekran koruyucuyu parolayla koru'yu 'Etkin' yap**

**Tanım:**

Bilgisayarda kullanılan ekran koruyucuların parola korumalı olup olmayacağını belirler.

Bu ayarı etkinleştirirseniz, tüm ekran koruyucular parola korumalı olur. Bu ayarı devre dışı bırakırsanız, hiçbir ekran koruyucuda parola koruması ayarlanamaz.

Bu ayar ayrıca, Kişiselleştirme ve Görüntü Denetim Masası'ndaki Ekran Koruyucu iletişim kutusunda bulunan "Parola korumalı" onay kutusunu devre dışı bırakır; böylece kullanıcılar parola koruması ayarını değiştiremez.

Bu ayarı yapılandırmazsanız, kullanıcılar her bir ekran koruyucu için parola koruması ayarlayıp ayarlamayacaklarını seçebilir.

Bir bilgisayarın parola korumalı olmasını sağlamak için, "Ekran Koruyucuyu etkinleştir" ayarını etkinleştirin ve "Ekran Koruyucu zaman aşımı" ayarını kullanarak bir zaman aşımı belirtir.

Not: Ekran Koruyucu sekmesini kaldırmak için "Ekran Koruyucuyu değiştirmeyi engelle" ayarını kullanın.

**Gerekçe:**

Bilgisayarın kullanıcısının bilgisayar başından kalkması durumunda, bu ayar yapılandırılmazsa oradan geçen herhangi biri bilgisayara erişebilecektir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz.

Kullanıcı Yapılandırması\Yönetim Şablonları\Denetim Masası\Kişiselleştirme\Ekran koruyucuyu parolayla koru

**Etki:**

Bu ayar yapılandırıldığında, kullanıcılar ekran koruyucudan çıkmak için parola girmek durumunda kalacaktır.


**'Ekran koruyucu zaman aşımı'nı 'Etkin:900' ya da daha aşağı yap**


**Tanım:**

Ekran koruyucu başlatılmadan önce geçmesi gereken kullanıcı boş kalma süresini belirtir.

Yapılandırıldığında, bu boşta kalma süresi en az 1 saniye ve en çok 86.400 saniye (veya 24 saat) arasında bir değer olarak ayarlanabilir. Sıfır olarak ayarlanırsa, ekran koruyucu başlatılmaz.

Aşağıdaki durumlarda bu ayarın etkisi yoktur:

  - Ayar devre dışı veya yapılandırılmamış.

  - Bekleme süresi sıfır olarak ayarlanmış.

  - "Ekran koruyucuyu etkinleştir" ayarı devre dışı bırakılmış.

  - Ne "Ekran koruyucu çalıştırılabilir adı" ayarı, ne de istemci bilgisayarın Kişiselleştirme ve Görüntü Denetim Masası istemcide geçerli, var olan bir ekran koruyucu programı belirtmiyor.

Yapılandırılmadığında, istemcideki Kişiselleştirme veya Görüntü Denetim Masası'nda bulunan Ekran Koruyucu iletişim kutusunda ayarlanan süre kullanılır. Varsayılan değer 15 dakikadır.

**Gerekçe:**

Bilgisayarın kullanıcısının bilgisayar başından kalkması durumunda, bu ayar (ve ekran koruyucunun parola ile korunması) yapılandırılmazsa oradan geçen herhangi biri bilgisayara erişebilecektir.

**İyileştirme:**

Tavsiye edilen yapılandırmayı gerçekleştirmek için, aşağıda verilen konfigürasyon dizinine gidiniz. *Etkin* seçeneğini seçiniz. İlgili ayarı *900* Saniye yapınız.

Kullanıcı Yapılandırması\Yönetim Şablonları\Denetim Masası\Kişiselleştirme\Ekran koruyucu zaman aşımı

**Etki:**

Bu ayar yapılandırıldığında, bilgisayar 15 dakika boş kaldığında otomatik olarak devreye girecektir. Ancak 15 dakika zaten varsayılan süre olduğundan, kullanıcıya etkisi minimal olacaktır.
