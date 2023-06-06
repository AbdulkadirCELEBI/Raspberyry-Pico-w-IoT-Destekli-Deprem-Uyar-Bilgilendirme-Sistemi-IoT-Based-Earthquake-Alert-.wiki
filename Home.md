# Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert
# INTRODUCTION
Deprem uyarı bilgilendirme sistemi projesi, deprem anında insanları uyararak can güvenliklerini ve maddi varlıklarını korumalarına yardımcı olmayı hedefleyen bir projedir. Bu proje genellikle deprem bölgelerinde yaşayan insanların deprem anında erken uyarı alabilmelerini sağlamak için tasarlanmıştır. 
Bu proje, genellikle bir dizi sensör ve veri işleme teknolojisi kullanır. Sensörler, deprem hareketlerini algılamak ve ölçmek için kullanılır. Bu sensörler, deprem sırasında meydana gelen titreşimleri algılar ve bu verileri işleme birimine ileterek deprem hareketlerinin şiddetini ve süresini belirleyebilmekte.
Bu proje, deprem anında hızlı ve güvenilir bir uyarı sistemi sağlayarak insanların güvenliğini artırmayı hedefler. Ayrıca, kurtarma ekiplerine de deprem anında daha hızlı hareket etmeleri için yardımcı olabilir. Geniş çapta uygulanması durumunda, depremlerden kaynaklanan kayıpları azaltabilir ve toplumun afetlere karşı direncini artırabilir.
# HARDWARE 
# [Raspberry Pico-W](https://www.raspberrypi.com/documentation/microcontrollers/raspberry-pi-pico.html#raspberry-pi-pico-w)
Projede kullandığım geliştirme kartı RP2040, Raspberry Pi tarafından geliştirilen ve Raspberry Pi Pico ve Pico-W adlı mikrodenetleyici kartında kullanılan bir çiptir. RP2040, ARM Cortex-M0+ işlemci çekirdeği temel alınarak tasarlanmış bir sistemdir. Bu çip, düşük maliyetli ve yüksek performanslı mikrodenetleyicilerin geliştirilmesi için kullanılan bir platformdur.RP2040, 133 MHz hızında çalışan çift çekirdekli bir işlemciye sahiptir ve 264 KB dahili RAM'e sahiptir. Ayrıca, 2 MB dahili flash belleği bulunur. Bu çip, geniş bir yelpazedeki mikrodenetleyici uygulamaları için optimize edilmiştir ve çok sayıda dijital ve analog giriş/çıkış pinine sahiptir. İnternet modülü takıldığında [Arduino](https://www.arduino.cc/) ile de yapılabilir. Raspberry Pico W kullanmamın nedeni üzerinde Wifi modülü bulunması ve Python dili ile kolay kodlanabilmesi. 
![picow-pinout](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/9c61949f-786a-4479-8371-c582ab1574bd)


# [MPU 6050 İvmeölçer ve Jiroskop Sensörü](https://invensense.tdk.com/wp-content/uploads/2015/02/MPU-6000-Datasheet1.pdf) 
Mpu6050 hava araçlarında, denge robotlarında veya birçok robot projesinde sıkça kullanılan sensörlerdir.Üzerinde 3 eksenli gyro ve 3 eksen açısal ivme ölçer olan IMU sensör kartıdır.Kart I2C protokolünü desteklediğinden üzerindeki pinler standart I2C pinleridir ve arduinonun standart I2C pinlerine takılmalıdır.Üzerinde voltaj regülatörü bulunduğundan 3v ile 5v arası voltajla beslenmektedir.Açısal ivme ölçer aralığı ± 2 ± 4 ± 8 ± 16 g, Gyro ölçüm aralağı ise + 250 500 1000 2000 ° / s ‘dir. MPU6050 dışında başka gyro sensörleride kullanılabilir ADXL-345 vb.

![MPU6050-Module-Pinout](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/dace8fa0-ec64-4b39-a7ba-376e2442f469)
![MEMS-Gyroscope-Working](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/43f85cc2-eab4-47c1-b6e0-a97373c6449a)
# AKIŞ DİYAGRAMI 
* Raspberry pi pico w internet bağlantısı yapılmakta.
* MPU6050 sensör verilerini sürekli bir döngü içerisinde kontrol etmekte.
* Gelen sensör verileri belirlenen eşiği aşarsa mesaj gönder fonksiyonunu çağırmakta.
* IFTTT mesaj tetiklenerek IFTTT üzerinden ayarlanan mesaj gönderilmekte ve aynı zamanda sesli uyarı verilmekte.

![Ekran Görüntüsü (29)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/4a628553-d819-495c-b097-f4fef9ca9e7e)
# SİSTEM KURULUMU
## Raspberry Pi Pico-W Kurulumu
Raspberry Pico ilk kurulum için öncelikle Raspberry Web sitesi üzerinden Micro Python dosyasını indirmemiz gereklidir. Bu dosyayı indirmek için [Tıklayınız.](https://www.raspberrypi.org/documentation/rp2040/getting-started/#getting-started-with-micropython) Kod kısmında UF2 dosyasını bulabilirsiniz.
![2 1-kisim](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/36a22e73-37c0-494d-8826-02b90c174f1a)
Bu dosyayı indirdikten sonra Raspberry Piconuzu elinize alınız. İlk öncelikle USB kablosunu bilgisayara bağlayınız. Bağladıktan sonra ise Raspberry Pico üzerinde bulunan Bootsel butonuna basarak bilgisayara bağlı olan kabloya Raspberry Pico takınız. Bu işlemi yapmanız ise birlikte Raspberry Pico iç dosyaları gözükecektir. Aşağıdaki şekilde.
![22-Kisim](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/d916c5d5-db0f-49e4-a92e-dc7360adbf74)
Yukarıda şekilde gözüken Raspberry Pico, şimdi ise indirdiğimiz bu dosyayı Pico W ya sürükleyerek yerleştirmemiz ile birlikte programlanmaya hazır olacaktır. Kodlama işlemini gerçekleştirmek için Thony programını kurmamız grekiyor.
# [Thonny Ide](https://thonny.org/)
## İndirme ve kurulum adımları.
![thonny](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/c5c80944-b17b-42e1-afc3-0de84ec137bd)
Thonny web sitesine giriş yaptıktan sonra ise bilgisayarınız işletim sistemine göre indirme buton tıklayınız. Benim bilgisayarım Windows olduğundan dolayı kırmızı dikdörtgen içindeki indirme buton indirmekteyim. İndikten sonra ise .exe dosyasının üzerine tıklayınız.
![1-3](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/755b3479-1f32-4a16-b4ed-702f93063165)
Yükleme ekranın gelmesi ile yükleme işlemi başlamaktadır. Buradan ise Next yani ileri kısmına tıklayınız.
![2-2](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/20dfffdc-4750-4377-a461-481b8ac26f70)
Bu kısımda ise Kabul ediyorum kısmı olan Üst kısımdaki tik dolduruyoruz ve Next ile devam ediyoruz.
![3-2](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/75fc49e3-6435-49a4-b60a-20ed5f8ed38b)
Bu kısımda ise dosyaların yükleneceği yeri tercih ediyoruz. Exe dosyası olarak verdiği şekilde Next butonuna tıklayınız.
![6-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/85f5bddf-ce79-4d7e-a31d-e8deb6b9f781)
Yüklemesi için tercihleriniz ekrana gelmektedir. Bu kısımda ise Install tıklıyoruz.
![7-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/5e680b52-b43d-480b-ab43-0f4cf0d1f634)
Yükleme işlemi başlamaktadır.
Yükleme işlemi bittikten sonra kod yazım kısmı karşımıza gelmekte.
![10-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/84b9a5a5-4d3a-448b-8ada-1741c349d489)
Bu ekranda kodlarımızı oluşturacağımız ve Konsol ekranında ise çıktılarımızı göreceğimiz kısım. Simdi ise Thonny programına Raspberry Pico kartımızı tanıtılması işlemini gerçekleştirelim. Üst menüde yer alan Araçlar buton tıklıyoruz. Ardından ise gelen ekranda Seçenekler kısmına tıklıyoruz.
![11-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/a3af4582-a98a-4c1a-9543-f356618e61ac)
Bu kısım Thonny programımızın ayar kısmıdır. Buradan isterseniz Tema ve Yazı Tiplerinden görünüm ve yazıların Font değiştirme ihtimaliniz vardır. Biz bu kısımda Yorumlayıcı Kısmına tıklıyoruz. Yukarıda gelen hangi cihaz kullanılsın kısmından Raspberry Pico veya Pico W  tercih ediyoruz.
![12-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/86e35390-7222-4e18-8c24-17df62ce5903)
Raspberry Picoyu Cihaz olarak tercih ettikten sonra Aşağı kısımda port seçeneği gelecektir. Simdi ise Raspberry Picoyu USB kablosu ile bilgisayara bağlamanız gereklidir. Bağladıktan sonra ise Bağlamış olduğunuz port Port seçeneklerinde çıkacaktır.
![13-1](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/6835522f-c4f5-4fae-85f8-c0e4af38ab0a)
Port tercihini de yukarıda gibi tercih ettikten sonra tamam demeniz ile birlikte Raspberry Pico kodlama aşamasına geçebilirsiniz. Port kısmında bulunan COM4 ibaresi bilgisayarınızın hangi USB kısmına takarsınız farklı ibare gösterir. Bunun nedeni ise her USB kendi isminin olmasıdır.
# [IFTTT](https://ifttt.com/explore)
FTTT “If This, Then That” anlamına gelir. IFTTT hem bir web sitesi hem de bir mobil uygulamadır. IFTTT, Twitter, Dropbox, Evernote, Nest, Fitbit, Amazon Alexa ve Google Assistant gibi sevdiğiniz yüzlerce uygulama ve cihazla daha fazla şeyler yapmanın ücretsiz bir yoludur. Bu projede hem mail hemde telefona indirilen IFTTT uygulaması üzerinden bildirim gönderme hizmetlerinden yararlandım.

![Ekran Görüntüsü (30)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/b69f5835-093a-447b-a35b-ee2350775430)

# Başlarken
Kendi uygulamanızı oluşturabilir veya mevcut kitaplıktan seçim yapabilirsiniz. Başkaları apletler oluşturmuş ve bunları toplulukla paylaşmış olabilir, bu yüzden ne yapacağınızdan emin değilseniz veya fikir arıyorsanız bir göz atın. IFTTT hesabınızı oluşturarak başlayın ve ilk IFTTT uygulamalarınızı kullanmak için aşağıdaki adımları izleyin.

Mevcut kitaplığa göz atmak için:

1. IFTTT.com’da oturum açın veya telefonunuzda IFTTT uygulamasını açın.
2. Sağ üst köşedeki Keşfet‘e tıklayın.

![Ekran Görüntüsü (33)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/45a50ca4-67ef-4324-a800-95e238e37bcb)

3.İlgilendiğiniz uygulamayı seçin.
4.Bağlan‘a tıklayın.
Kendi uygulamanızı oluşturmak ve onu biraz daha özelleştirmek istiyorsanız, bu mümkündür ve yalnızca birkaç tıklama alır:

1.IFTTT.com‘da oturum açın.
2.Sağ üst köşedeki Oluştur‘a tıklayın.
3.Tetikleyicinizi tanımlamak için If This’in yanındaki Ekle‘ye tıklayın.

![Ekran Görüntüsü (34)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/2cfb5c10-ac66-45ea-a330-38a45b5164ab)
4.Ardından, bundan sonra ne olacağını yapılandırmak için Sonra O (Than That) ile aynısını yapın.
5.Eylemi çalıştırmadan önce belirli bir bekleme süresi eklemek için Eğer ve Sonra arasındaki + simgesine tıklayın. Bu, güvenlik sisteminizi ekstra bir gecikme ile otomatik olarak kurmak istiyorsanız yararlı olabilir.
6.Ücretsiz üyelikle bu kadar ileri gidebilirsiniz. Bir Pro aboneliği, Tek bir tetikleyici ile birkaç eylemi çalıştırabilmeniz için Sonra altına daha fazla eylem eklemenizi sağlar.
7.İşiniz bittiğinde Devam‘ı tıklayın.

![Ekran Görüntüsü (35)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/e8e149da-966e-4493-ae34-764f3d3a44d7)

8.Uygulamanıza bir ad verin ve Bitir‘e tıklayın.

![Ekran Görüntüsü (36)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/c3589d81-34cd-44d8-8da1-48f712a1bcf6)

Yazacağınız kod üzerinden Webhooks kullandıysanız tetikleme için API Key e ihtiyacınız olacak
![Ekran Görüntüsü (37)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/88d68329-7e60-42a1-96c7-f0f3fd93a92f)
Sağ profil bölümünden Servislerim e girip ordan Webhooks  servisi tıklayıp Documentation a tıklayıp api keyinizi görebilirsiniz.

![Ekran Görüntüsü (38)](https://github.com/AbdulkadirCELEBI/Raspberyry-Pico-w-IoT-Destekli-Deprem-Uyar-Bilgilendirme-Sistemi-IoT-Based-Earthquake-Alert-/assets/45809955/c565fdce-4b83-4ec9-8ea9-501bf5dc4d9f)


