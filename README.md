# Trex Web Research

## 1.HTML,CSS ve Modern Web Temelleri
HTML5,internet sitelerinde kodu görselleştirmek için kullanılan HyperText Markup Language'ın beşinci versiyonudur.Diğer versiyonlarından farkı,bu versiyonda sadece görselleştirmeyi değil,birçok görevi de tamamlama imkanı sağlamayı hedeflemektedir.
HTML5'de kullanılan bazı elementler:
  1. article:Bu etiket, ana kısımda yazı içerikleri ekleyebileceğimiz alanı tanımlar.
  2. aside:Bu etiket,yan kısımdaki kenar çubuğunu temsil eder.
  3. section:Bu etiket,sayfada bir bölüm tanımlar.article'dan farkı buraya başlık konmasının   gerekmesidir.
  4. header:Bu etiket,içeriğin bölüm veya sayfa başlığı olduğunu belirtir.
  5. footer:Bu etiket,içeriğin bölüm alt bilgisi olduğunu gösterir.
  6. nav:Bu etiket kullanılarak bir içeriğe bağlantı veya bağlantılar eklenebilir.
  7. <main>:Bu etiket,sayfa içeriğinin ana kökünü belirler.
Bu elementler gelmeden önce,div etiketi kullanılıyordu ve bunların id ve class özelliğine bu elementler yazılarak sınıflandırılıyordu.Fakat bunu arama motorları tam olarak tanımlayamıyordu.Bu etiketler ile tanımlama kolaylaşmıştır.

CSS'te kutu modeli kullanılmaktadır.Bu kutu modeli,oluşturulan bütün içeriklerde geçerlidir.Kutu modelinde 4 bölüm vardır:
  1. **Content**:Kutuda içerik koyabilmemizi sağlar.
  
  2. **Padding**:Kutuda içerik ile sınır arasındaki alandır.

  3. **Border**:İçerik kutusu ile dolgu kutusunu çevreler.

  4. **Margin**:Oluşturulan kutu ile sınır arasındaki alanı temsil eder.

  5. **Box-sizing**:Bir kutuya boyutunu nasıl hesaplayacağını açıklar.

Flexbox,websitenin boyutu değiştiğinde belirtilen içerik kutularını orantılı olarak değiştiren bir modeldir.Grid ise katı boyut kuralları olan,web sitesi değişse bile boyutunu değiştirmeyen modeldir.Flexbox tek boyutludur,yani yatay veya dikey eksene göre kutuları ayarlar.Fakat içerik konusunda esneklik sağlar.Grid iki boyutludur,yani hem yatay,hem de dikey eksene göre kutular ayarlanır.Burada sadece belirtilen düzene göre kutular belirlenir.
Flexbox,eğer tek boyutlu bir düzen kullanılacaksa ve kutular içeriğin boyutuna göre belirlenecekse kullanılmalıdır.Grid ise,eğer iki boyutlu bir düzen kullanılacaksa ve kutular belirtilen düzen formatında ayarlanacaksa kullanılmalıdır.

Responsive Web Design,internet sitelerini farklı boyutları da düşünerek yaratmamızı sağlayan bir yöntemdir.Burada farklı monitör,televizyon ya da telefonlarda web sitesinin ulaşılabilir olması amaçlanmaktadır.Kullanılan yöntemlerden birisi olan mobile-first approach,mobil telefonlara göre kodlamaya başlayıp büyük ekranlara geçerekten kodlama yöntemidir.Media queries,websitesinin farklı boyutlara göre ayrı bir şekilde kodlamamızı sağlar.Breakpoint ise bu kodlanan querylerin ne zaman gerçekleşeceğini belirtir.
Formlar,bilgi göndermek için etkileşimli kontroller içeren bir yer işareti türüdür.
