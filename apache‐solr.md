
# SOLR CONCEPTS

## Documents, Fields, and Schema Design
Solr'un temel önermesi basittir. Ona bir sürü bilgi verirsiniz, daha sonra ona sorular sorabilir ve istediğiniz bilgi parçasını bulabilirsiniz.

Tüm bilgileri girdiğiniz kısma **indexing(indeksleme)** veya **updating(güncelleme)** denir. Bir soru sorduğunuzda, buna **query(sorgu)** denir.

Solr'un nasıl çalıştığını anlamanın bir yolu, gevşek yapraklı bir yemek tarifleri kitabı düşünmektir. Kitaba her tarif eklediğinizde, arkadaki dizini güncellersiniz. Her bir malzemeyi ve yeni eklediğiniz tarifin sayfa numarasını listelersiniz. Diyelim ki yüz tarif eklediniz. Dizini kullanarak, malzeme olarak garbanzo fasulyesi, enginar veya kahve kullanılan tüm tarifleri çok hızlı bir şekilde bulabilirsiniz. Dizini kullanmak, her bir tarife tek tek bakmaktan çok daha hızlıdır. Bin ya da bir milyon tariften oluşan bir kitap düşünün.

Solr, birçok farklı alana veya girdi türüne sahip bir dizin oluşturmanıza olanak tanır. Yukarıdaki örnek, tek bir alanla (malzemeler) bir dizinin nasıl oluşturulacağını göstermektedir. Dizinde Asya, Cajun veya vegan gibi tarifin pişirme stili için başka alanlara sahip olabilir ve hazırlama süreleri için bir dizin alanına sahip olabilirsiniz. Solr, "İçeriğinde kan portakalı olan Cajun tarzı hangi tarifler 30 dakikadan daha kısa sürede hazırlanabilir?" gibi soruları yanıtlayabilir.

Şema, Solr'a girdi belgelerinden nasıl dizin oluşturması gerektiğini söylediğiniz yerdir.

### Solr Dünyayı Nasıl Görüyor?

Solr'un temel bilgi birimi, bir şeyi tanımlayan bir veri kümesi olan **Document(belge)**dir. Bir yemek tarifi belgesi malzemeleri, talimatları, hazırlama süresini, pişirme süresini, gereken araçları vb. içerir. Örneğin bir kişi hakkındaki bir belge, kişinin adını, biyografisini, en sevdiği rengi ve ayakkabı numarasını içerebilir. Bir kitap hakkındaki bir belge başlık, yazar, yayın yılı, sayfa sayısı vb. bilgileri içerebilir.

Solr evreninde belgeler, daha spesifik bilgi parçaları olan **Fields(alanlar)**dan oluşur. Ayakkabı numarası bir alan olabilir. Ad ve soyad birer alan olabilir. 

Alanlar farklı türde veriler içerebilir. Örneğin bir ad alanı metindir (karakter verisi). Bir ayakkabı numarası alanı kayan noktalı bir sayı olabilir, böylece 6 ve 9,5 gibi değerler içerebilir. Açıkçası, alanların tanımı esnektir (örneğin, bir ayakkabı numarası alanını kayan nokta sayısı yerine bir metin alanı olarak tanımlayabilirsiniz), ancak alanlarınızı doğru tanımlarsanız, Solr bunları doğru bir şekilde yorumlayabilir ve kullanıcılarınız bir sorgu gerçekleştirdiklerinde daha iyi sonuçlar alırlar.

Alan türünü belirterek Solr'a bir alanın ne tür veriler içerdiğini söyleyebilirsiniz. Alan türü, Solr'a alanın nasıl yorumlanacağını ve nasıl sorgulanabileceğini söyler.

Bir belge eklediğinizde, Solr belgenin alanlarındaki bilgileri alır ve bu bilgileri bir dizine ekler. Bir sorgu gerçekleştirdiğinizde, Solr dizine hızlı bir şekilde başvurabilir ve eşleşen belgeleri döndürür.

### Field Analysis

Alan analizi, Solr'a bir dizin oluştururken gelen verilerle ne yapması gerektiğini söyler. Bu işlem için daha doğru bir ad **processing(işleme)** veya hatta **digestion(sindirme)** olabilir, ancak resmi adı **analysis(analiz)**dir.

Örneğin, bir kişi belgesindeki biyografi alanını düşünün. Hayatlarında ketçap, yusufçuk ya da kriptografi ile ilgili herhangi bir şey olan kişileri hızlı bir şekilde bulabilmeniz için biyografinin her kelimesinin indekslenmesi gerekir.

Ancak, bir biyografi muhtemelen önemsemediğiniz ve dizininizin şişmesine neden olacak pek çok kelime içerecektir - "the", "a", "to" ve benzeri kelimeler. Ayrıca, biyografinin "Ketçap" kelimesini içerdiğini varsayalım. Eğer bir kullanıcı "ketçap" için bir sorgu yaparsa, biyografide büyük harfle yazılmış bir kelime olmasına rağmen Solr'un size bu kişi hakkında bilgi vermesini istersiniz.

Bu iki sorunun da çözümü alan analizidir. Biyografi alanı için Solr'a biyografiyi kelimelere nasıl ayıracağını söyleyebilirsiniz. Solr'a tüm sözcükleri küçük harf yapmak istediğinizi söyleyebilir ve Solr'a aksan işaretlerini kaldırmasını söyleyebilirsiniz.

### Solr’s Schema File

Solr, anlaması beklenen alan türleri ve alanlarla ilgili ayrıntıları bir şema dosyasında saklar. Bu dosya **managed-schema.xml** veya **schema.xml** olarak adlandırılır. Aradaki fark, kurulumunuzda Solr'un şemasını nasıl yönetmeyi planladığınıza göre belirlenir: **programmatically(programlı olarak)** veya **hand-editing(elle düzenleyerek)**.

Şema ile ilgili önemli bir gerçek, bunun bir *Solr kavramı* olduğudur. Dizininizdeki gerçek veriler Lucene'de saklanır ve Lucene'de şema kavramı yoktur. Bu, şema dosyasında yapılan değişikliklerin dizinde zaten saklanan veriler üzerinde herhangi bir etkisi olmayacağı anlamına gelir. Aslında, verilerinizi yeniden indekslemeden şemayı değiştirmek, indekste ciddi sorunlara neden olabilir. Tek çözümün verilerinizi tamamen yeniden indekslemektir.

İndekslemeyi planladığınız veriler hakkında düşünmeye çalışmak iyi bir uygulamadır: ne tür veriler? Nasıl arama yapabilmek istiyorsunuz? Belgelerdeki alanlar kullanıcılara nasıl gösterilecek? Henüz emin değilseniz, belgelerinizdeki verilerin varsayılan ayarlarla nasıl indekslendiğini görmek için bazı test indeksleme çalışmaları planlayın. Uygulama planınıza yineleme için biraz zaman ekleyin ve küçük adımlarla başlayın. Tüm belgelerinizi indekslemeden önce şemanızı ne kadar çok tanımlayabilirseniz, kullanıcılarınız için başarılı bir arama uygulaması oluşturma şansınız o kadar yüksek olur.

>GLOSSARY kısmından Solr Scheme
> Solr dizin Şeması, dizine eklenecek alanları ve alanın türünü (metin, tamsayılar vb.) tanımlar. Varsayılan olarak şema verileri, Şema API'si kullanılarak çalışma zamanında "managed(yönetilebilir)" ve genellikle Solr'un gerektiğinde değiştirdiği `managed-schema.xml` adlı bir dosyada tutulur, ancak bir koleksiyon, yalnızca başlangıçta insan tarafından düzenlenen bir yapılandırma dosyasından (genellikle `schema.xml` adlı) yüklenen statik bir Şema kullanacak şekilde yapılandırılabilir. Ayrıntılar için Şema Fabrikası Yapılandırması bölümüne bakın.

## Solr Indexing

Bu bölümde dizinleme süreci açıklanmaktadır: Solr dizinine içerik ekleme ve gerekirse bu içeriği değiştirme veya silme.

Bir indekse içerik ekleyerek Solr tarafından aranabilir hale getiriyoruz.

Bir Solr dizini, XML dosyaları, virgülle ayrılmış değer (CSV) dosyaları, bir veritabanındaki tablolardan çıkarılan veriler ve Microsoft Word veya PDF gibi yaygın dosya biçimlerindeki dosyalar dahil olmak üzere birçok farklı kaynaktan veri kabul edebilir.


Solr indeksine veri yüklemenin en yaygın üç yolu şunlardır:

-   [](https://solr.apache.org/guide/solr/latest/indexing-guide/indexing-with-tika.html)Office, Word, PDF ve diğer özel formatlar gibi ikili dosyaları veya yapılandırılmış dosyaları almak için Apache Tika üzerine kurulmuş [Solr Cell ve Apache Tika ile indeksleme .](https://solr.apache.org/guide/solr/latest/indexing-guide/indexing-with-tika.html)
    
-   Solr sunucusuna HTTP isteklerinin üretilebildiği her ortamdan HTTP istekleri göndererek XML dosyalarının yüklenmesi.
    
-   Solr'un Java İstemci API'si ( [İstemci API'leri](https://solr.apache.org/guide/solr/latest/deployment-guide/client-apis.html) bölümünde daha ayrıntılı olarak açıklanmıştır ) aracılığıyla veri almak için özel bir Java uygulaması yazmak. Java API'sini kullanmak, bir İçerik Yönetim Sistemi (CMS) gibi bir Java API sunan bir uygulama ile çalışıyorsanız en iyi seçim olabilir.
    

Verileri almak için kullanılan yöntemden bağımsız olarak, bir Solr dizinine girilen veriler için ortak bir temel veri yapısı vardır: her biri bir _ada_ sahip ve boş olabilecek _içerik içeren birden fazla_ _alan_ içeren bir _belge_ . Alanlardan biri genellikle benzersiz bir kimlik alanı olarak atanır (bir veritabanındaki birincil anahtara benzer), ancak benzersiz bir kimlik alanının kullanımı Solr tarafından kesinlikle gerekli değildir.

Alan adı dizinle ilişkili Şemada tanımlanmışsa, içerik tokenize edildiğinde bu alanla ilişkili analiz adımları içeriğe uygulanır. Şemada açıkça tanımlanmayan alanlar ya yok sayılır ya da alan adıyla eşleşen bir alan varsa [dinamik bir alan tanımıyla](https://solr.apache.org/guide/solr/latest/indexing-guide/dynamic-fields.html)  eşleştirilir.


### The Solr Example Directory

Solr "-e" seçeneği ile başlatıldığında, _example/_ dizini oluşturulan örnek Solr örnekleri için temel dizin olarak kullanılacaktır. Bu dizin ayrıca çeşitli örneklerde dizin oluşturmayı denemek için kullanabileceğiniz çeşitli biçimlerdeki örnek belgeleri içeren bir _example/exampledocs/_ alt dizini içerir.

### The curl Utility for Transferring Files

Bu bölümdeki talimatların ve örneklerin çoğu , bir URL aracılığıyla içerik aktarmak için `curl` yardımcı programı kullanır. `curl` HTTP, FTP ve diğer birçok protokol üzerinden veri gönderir ve alır. Çoğu Linux dağıtımına vardır. [http://curl.haxx.se/download.html](http://curl.haxx.se/download.html) adresinde Linux, Windows ve diğer birçok işletim sistemi için `curl` indirmelerini bulabilirsiniz . Belgeler burada mevcuttur: [http://curl.haxx.se/docs/manpage.html](http://curl.haxx.se/docs/manpage.html)

>ÖNEMLİ
>
> Veri göndermek için curl veya diğer komut satırı araçlarını kullanmak örnekler veya testler için uygundur, ancak üretim ortamlarındaki güncellemeler için en iyi performansı elde etmek için önerilen yöntem değildir. Solr Cell veya bu bölümde açıklanan diğer yöntemlerle daha iyi performans elde edersiniz.
>
>Curl yerine GNU wget (http://www.gnu.org/software/wget/) gibi yardımcı programları kullanabilir veya komut satırı seçenekleri farklı olsa da GET ve POST'ları Perl ile yönetebilirsiniz.

## Searching in Solr

Solr, arama için zengin ve esnek bir dizi özellik sunar. Bu esnekliğin kapsamını anlamak için, bir Solr aramasında yer alan adımlara ve bileşenlere genel bir bakışla başlamak yararlı olacaktır.

Bir kullanıcı Solr'da bir arama çalıştırdığında, arama sorgusu bir **request handler(istek işleyicisi)** tarafından işlenir. İstek işleyici, Solr bir isteği işlediğinde kullanılacak mantığı tanımlayan bir Solr eklentisidir. Solr çeşitli istek işleyicilerini destekler. Bazıları arama sorgularını işlemek için tasarlanırken, diğerleri index replication(dizin çoğaltma) gibi görevleri yönetir.

Arama uygulamaları varsayılan olarak belirli bir istek işleyicisi seçer. Ayrıca uygulamalar, kullanıcıların farklı bir istek işleyicisini tercih ederek varsayılan seçimi geçersiz kılmasına izin verecek şekilde yapılandırılabilir.

Bir arama sorgusunu işlemek için, bir istek işleyicisi sorgunun terimlerini ve parametrelerini yorumlayan bir **query parser(sorgu ayrıştırıcısı)**nı çağırır. Farklı sorgu ayrıştırıcıları farklı sözdizimlerini destekler. Solr'un varsayılan sorgu ayrıştırıcısı [Standard Query Parser(Standart Sorgu Ayrıştırıcısı)](https://solr.apache.org/guide/solr/latest/query-guide/standard-query-parser.html) veya daha yaygın olarak "lucene" sorgu ayrıştırıcısı olarak bilinir. Solr ayrıca [DisMax Query Parser](https://solr.apache.org/guide/solr/latest/query-guide/dismax-query-parser.html) [Extended DisMax (eDisMax) Query Parser](https://solr.apache.org/guide/solr/latest/query-guide/edismax-query-parser.html) içerir.

Standart sorgu ayrıştırıcısının sözdizimi aramalarda daha fazla hassasiyet sağlar, ancak DisMax sorgu ayrıştırıcısı hatalara karşı çok daha toleranslıdır. DisMax sorgu ayrıştırıcısı, kullanıcılara nadiren sözdizimi hataları gösteren Google gibi popüler arama motorlarınınkine benzer bir deneyim sunmak üzere tasarlanmıştır. Genişletilmiş DisMax sorgu ayrıştırıcısı, DisMax'in hataları işleyen geliştirilmiş bir sürümüdür.

Buna ek olarak, tüm sorgu ayrıştırıcıları tarafından kabul edilen [Common Query Parameters(Ortak Sorgu Parametreleri)](https://solr.apache.org/guide/solr/latest/query-guide/common-query-parameters.html) vardır.

Bir sorgu ayrıştırıcısının girdisi şunları içerebilir:

- arama metni(strings)--yani dizinde aranacak terimler

- belirli metinelerin veya alanların önemini artırarak, arama terimleri arasında Boolean mantığı uygulayarak veya içeriği arama sonuçlarından hariç tutarak sorguya ince ayar yapmak için parametreler

- sonuçların sunulacağı sırayı belirtmek veya yanıtı arama uygulamasının şemasının belirli alanlarıyla sınırlamak gibi sorgu yanıtının sunumunu kontrol etmek için parametreler.

Arama parametreleri bir **filtre** sorgusu da belirtebilir. Bir arama yanıtının parçası olarak, bir filtre sorgusu tüm indekse karşı bir sorgu çalıştırır ve sonuçları önbelleğe alır. **Solr filtre sorguları için ayrı bir önbellek ayırdığından, filtre sorgularının stratejik kullanımı arama performansını artırabilir.**

Benzer adlarına rağmen, sorgu filtreleri analiz filtreleriyle ilgili değildir. Filtre sorguları, dizinde zaten bulunan verilere karşı arama zamanında sorgular gerçekleştirirken, tokenizer'lar gibi analiz filtreleri, belirtilen kuralları izleyerek dizine ekleme için içeriği ayrıştırır.

Bir arama sorgusu, arama yanıtında belirli terimlerin **highlighted(vurgulanmasını)** isteyebilir; yani, seçilen terimler arama sonuçları ekranında "öne çıkacak" şekilde renkli kutularda görüntülenecektir. [Vurgulama](https://solr.apache.org/guide/solr/latest/query-guide/highlighting.html), bir aramada döndürülen uzun belgelerde ilgili pasajları bulmayı kolaylaştırabilir. Solr çok terimli vurgulamayı destekler. Solr, terimlerin nasıl vurgulanacağını kontrol etmek için zengin bir arama parametreleri kümesi içerir.

Arama yanıtları, vurgulanan metni içeren parçacıkları (belge alıntıları) içerecek şekilde de yapılandırılabilir.

Kullanıcıların aradıkları içeriği bulmalarına yardımcı olmak için Solr, daha fazla keşfe yardımcı olmak üzere arama sonuçlarını gruplandırmanın iki özel yolunu destekler: **faceting(facet: birşeyin belirli bir kısmı veya yönü)** ve **clustering(kümeleme)**.

[Faceting](https://solr.apache.org/guide/solr/latest/query-guide/faceting.html), arama sonuçlarının indekslenmiş terimlere göre kategoriler halinde düzenlenmesidir. Her kategoride Solr, ilgili terim için hit count(isabet sayısı)nı rapor eder ve buna **facet constraint(faset kısıtlaması)** denir. Faceting, kullanıcıların film siteleri ve ürün inceleme siteleri gibi çok sayıda kategorinin ve bir kategori içinde çok sayıda öğenin bulunduğu sitelerdeki arama sonuçlarını keşfetmesini kolaylaştırır.

Aşağıdaki ekran görüntüsü, Solr'u kullanan ilk site olan CNET Web sitesinden (CBS Interactive Inc.) bir fasetleme örneğini göstermektedir.

![](https://solr.apache.org/guide/solr/latest/getting-started/_images/searching-in-solr/cnet-faceting.png)

Faceting, arama uygulamaları dizine eklendiğinde tanımlanan alanları kullanır. Yukarıdaki örnekte, bu alanlar dijital kameraları tanımlamak için yararlı olan bilgi kategorilerini içerir: üretici, çözünürlük ve yakınlaştırma aralığı.

>"Faceted search" (yüzlü arama veya yönlendirilmiş arama), kullanıcıların büyük veri kümeleri içinde arama sonuçlarını daraltmalarına ve filtrelemelerine olanak tanıyan bir arama tekniğidir. Bu teknik, özellikle e-ticaret siteleri, kütüphane katalogları ve diğer büyük veri tabanlarında yaygın olarak kullanılır.
>
>**Faceted Search'ün Temel Özellikleri:**
>
>* **Çoklu Filtreleme:** Kullanıcılar, aynı anda birden fazla filtreleme kriteri kullanarak arama sonuçlarını daraltabilirler. Örneğin, bir e-ticaret sitesinde hem marka hem de fiyat aralığına göre filtreleme yapılabilir.
>* **Kategorilere Göre Filtreleme:** Arama sonuçları, önceden tanımlanmış kategorilere (yüzlere) göre filtrelenebilir. Bu kategoriler, ürün özellikleri, fiyat aralıkları, markalar veya diğer ilgili kriterler olabilir.
>* **Dinamik Filtreler:** Filtreleme seçenekleri, arama sonuçlarına göre dinamik olarak güncellenir. Bu, kullanıcıların sadece mevcut sonuçlarla ilgili filtreleme seçeneklerini görmelerini sağlar.
>* **Kullanıcı Dostu Arayüz:** Faceted search, genellikle kullanıcıların kolayca anlayabileceği ve kullanabileceği bir arayüze sahiptir. Filtreleme seçenekleri, genellikle kenar çubuklarında veya açılır menülerde görüntülenir.
>
>**Faceted Search'ün Avantajları:**
>
>* **Gelişmiş Arama Deneyimi:** Kullanıcıların aradıkları ürünü veya bilgiyi daha hızlı ve kolay bir şekilde bulmalarını sağlar.
>* **Daha İyi Dönüşüm Oranları:** E-ticaret sitelerinde, kullanıcıların aradıkları ürünleri daha kolay bulmaları, satın alma olasılıklarını artırır.
>* **Veri Keşfi:** Kullanıcıların büyük veri kümeleri içinde yeni ilişkiler ve desenler keşfetmelerine yardımcı olur.
>
>**Faceted Search'ün Kullanım Alanları:**
>
>* **E-ticaret Siteleri:** Ürünleri kategori, marka, fiyat, boyut, renk gibi özelliklere göre filtrelemek için kullanılır.
>* **Kütüphane Katalogları:** Kitapları yazar, konu, yayın tarihi gibi kriterlere göre filtrelemek için kullanılır.
>* **Veri Analizi Araçları:** Büyük veri kümelerini analiz etmek ve görselleştirmek için kullanılır.
>* **Haber Siteleri:** Haberleri kategori, tarih, yazar gibi kriterlere göre filtrelemek için kullanılır.
>
> Özetle, faceted search, kullanıcıların büyük veri kümeleri içinde arama sonuçlarını etkili bir şekilde daraltmalarına ve filtrelemelerine olanak tanıyan güçlü bir arama tekniğidir.

>

**Clustering(Kümeleme)**, arama sonuçlarını içerik dizine eklendiğinde değil, arama yapıldığında keşfedilen benzerliklere göre gruplandırır. Kümeleme sonuçları genellikle faceted search(yönlü arama) sonuçlarında bulunan düzgün hiyerarşik organizasyondan yoksundur, ancak kümeleme yine de yararlı olabilir. Arama sonuçları arasında beklenmedik ortaklıkları ortaya çıkarabilir ve kullanıcıların gerçekten aradıkları şeyle ilgili olmayan içeriği elemelerine yardımcı olabilir.

Solr ayrıca, kullanıcıların daha önceki bir sorguda döndürülen belirli terimlere odaklanan yeni sorgular göndermelerini sağlayan [MoreLikeThis](https://solr.apache.org/guide/solr/latest/query-guide/morelikethis.html) adlı bir özelliği de destekler. MoreLikeThis sorguları, kullanıcılara ek yardım sağlamak için fasetleme veya kümelemeden yararlanabilir.

[Response Writer(Yanıt yazarı)](https://solr.apache.org/guide/solr/latest/query-guide/response-writers.html) adı verilen bir Solr bileşeni, sorgu yanıtının son sunumunu yönetir. Solr, XML Yanıt Yazıcısı ve JSON Yanıt Yazıcısı dahil olmak üzere çeşitli yanıt yazıcıları içerir.

Aşağıdaki diyagram arama sürecinin bazı temel unsurlarını özetlemektedir.

![](https://solr.apache.org/guide/solr/latest/getting-started/_images/searching-in-solr/search-process.png)

## Relevance

**Relevance(İlgililik)**, bir sorgu yanıtının bilgi arayan bir kullanıcıyı tatmin etme derecesidir. Diğer bir deyişle Bir belgenin kullanıcı tarafından yapılan aramaya uygunluğu.

Bir sorgu yanıtının uygunluğu, sorgunun gerçekleştirildiği bağlama bağlıdır. Tek bir arama uygulaması, farklı ihtiyaçları ve beklentileri olan kullanıcılar tarafından farklı bağlamlarda kullanılabilir. Örneğin, bir iklim verileri arama motoru, uzun vadeli iklim trendlerini inceleyen bir üniversite araştırmacısı, ilkbaharın son donunun olası tarihini hesaplamakla ilgilenen bir çiftçi, yağış modelleri ve sellerin sıklığıyla ilgilenen bir inşaat mühendisi ve bir bölgeye tatil yapmayı planlayan ve yanına ne alacağını merak eden bir üniversite öğrencisi tarafından kullanılabilir. Bu kullanıcıların motivasyonları farklılık gösterdiğinden, bir sorguya verilen herhangi bir yanıtın uygunluğu da farklılık gösterecektir.

Sorgu yanıtları ne kadar kapsamlı olmalıdır? Genel olarak alaka düzeyi gibi, bu sorunun cevabı da aramanın bağlamına bağlıdır. Bir sorguya yanıt olarak belirli bir belgeyi bulamamanın maliyeti, mahkeme celbine yanıt olarak yapılan yasal bir e-keşif araması gibi bazı bağlamlarda yüksek, düzinelerce veya yüzlerce kek tarifi içeren bir Web sitesinde kek tarifi araması gibi diğerlerinde ise oldukça düşüktür. Solr'u yapılandırırken, kapsamlılığı timeliness(zamanlılık) ve kullanım kolaylığı gibi diğer faktörlere karşı tartmalısınız.

E-keşif ve yemek tarifi örnekleri, alaka düzeyiyle ilgili iki kavramın önemini göstermektedir:

-   **Precision(Kesinlik/Hassasiyet),** döndürülen sonuçlardaki alakalı belgelerin yüzdesidir.
    
-   **Recall(Geri çağırma)** , sistemdeki tüm ilgili sonuçlardan döndürülen ilgili sonuçların yüzdesidir. Mükemmel geri çağırma elde etmek önemsizdir: her sorgu için koleksiyondaki her belgeyi döndürmeniz yeterlidir. Yani Recall bir arama motorunun, bir kullanıcının sorgusuna olası tüm eşleşmeleri getirme yeteneğidir.
    

Yukarıdaki örneklere geri dönersek, bir e-keşif arama uygulamasının bir celp ile ilgili tüm belgeleri döndürerek %100 geri çağırmaya sahip olması önemlidir. Ancak bir tarif uygulamasının bu derece kesinlik sunması çok daha az önemlidir. Bazı durumlarda, gündelik bağlamlarda çok fazla sonuç döndürmek kullanıcıları bunaltabilir. Bazı bağlamlarda, daha yüksek alakalı olma olasılığı olan daha az sonuç döndürmek en iyi yaklaşım olabilir.

Kesinlik ve geri çağırma kavramlarını kullanarak, bir belge koleksiyonu için kullanıcılar ve sorgular arasındaki alaka düzeyini ölçmek mümkündür. Mükemmel bir sistem her kullanıcı ve her sorgu için %100 kesinlik ve %100 geri çağırma değerine sahip olacaktır. Başka bir deyişle, ilgili tüm belgeleri getirir ve başka hiçbir şey getirmez. Pratik anlamda, gerçek sistemlerde kesinlik ve geri çağırma hakkında konuşurken, en yaygın (ve kullanışlı) on sonuç olmak üzere belirli sayıda sonuçta kesinlik ve geri çağırmaya odaklanmak yaygındır.

Yönlendirme, sorgu filtreleri ve diğer arama bileşenleri sayesinde bir Solr uygulaması, kullanıcılara en alakalı sonuçları döndürmek için kullanıcıların aramalarında ince ayar yapmalarına yardımcı olacak esneklikle yapılandırılabilir. Yani Solr, belirli bir kullanıcı topluluğunun ihtiyaçlarını karşılamak için hassasiyet ve geri çağırmayı dengeleyecek şekilde yapılandırılabilir.

Bir Solr uygulamasının yapılandırılmasında şunlar dikkate alınmalıdır:

-   Kullanıcılarının ihtiyaçları (bu ihtiyaçlar arasında keskinlik, kullanım kolaylığı ve yanıt hızı da yer alabilir)
    
-   Bu kullanıcılar için çeşitli bağlamlarda anlamlı olan kategoriler (örneğin tarihler, ürün kategorileri veya bölgeler)
    
-   belgelerin doğal alaka düzeyi (örneğin, resmi bir ürün açıklamasının veya SSS'nin her zaman arama sonuçlarının en üstünde döndürülmesini sağlamak mantıklı olabilir)
    
-   belgelerin yaşının önemli olup olmadığı (bazı bağlamlarda, en son belgeler her zaman en önemli olabilir)

Tüm bu faktörleri akılda tutarak, bir Solr dağıtımının planlama aşamalarında, arama uygulamasının örnek sorgular için döndürmesi gerektiğini düşündüğünüz yanıt türlerinin taslağını çıkarmak genellikle yararlı olur. Uygulama kurulup çalışmaya başladıktan sonra, odak grupları, kurum içi testler, [TREC(http://trec.nist.gov/) testleri ve A/B testleri gibi bir dizi test metodolojisi kullanarak uygulamanın yapılandırmasını kullanıcıların ihtiyaçlarını en iyi şekilde karşılayacak şekilde ayarlayabilirsiniz.

Alaka düzeyi hakkında daha fazla bilgi için Grant Ingersoll'un [Debugging Search Application Relevance Issues](https://lucidworks.com/post/debugging-search-application-relevance-issues/) başlıklı blog yazısına bakın.

## Quick Start

Hızlı başlangış için  Apache Solr Belgelerindeki yönergeler takip edilmiştir.

1. [Apache Solr Download](https://solr.apache.org/downloads.html) sitesinden binary release veya Docker image indirilir. Deneme amaçlı ben binary realase indirdim. 

2.  Aşağıdaki komut ile dizine genişletildi. 

```sh
tar -xzf solr-{solr-full-version}.tgz
cd solr-{solr-full-version}/
```

3. Şimdi zookeepr (built-in geliyor. Ayrı kurulum yapmayacağız.) ve 2 solr nodu ayağa kaldıralım. Sitedeki örnekte 2 shard olduğu için 2 node gerekiyor. 

```sh
# bu komut ilk nodu ve zookeper'ı ayağa kaldırır.  ilk nodeun servis portu 
bin/solr start -c

#ikinci solr instance'ını ayağa kaldıralım. aynı makinede çalıştıracağımız için port veriyoruz. 
bin/solr start -c -z localhost:9983 -p 8984
'''

4. Collection oluşturma

```sh
curl --request POST \
--url http://localhost:8983/api/collections \
--header 'Content-Type: application/json' \
--data '{
  "name": "techproducts",
  "numShards": 1,
  "replicationFactor": 1
}'
```

5. Şema tanımla

```sh
 curl --request POST \
  --url http://localhost:8983/api/collections/techproducts/schema \
  --header 'Content-Type: application/json' \
  --data '{
  "add-field": [
    {"name": "name", "type": "text_general", "multiValued": false},
    {"name": "cat", "type": "string", "multiValued": true},
    {"name": "manu", "type": "string"},
    {"name": "features", "type": "text_general", "multiValued": true},
    {"name": "weight", "type": "pfloat"},
    {"name": "price", "type": "pfloat"},
    {"name": "popularity", "type": "pint"},
    {"name": "inStock", "type": "boolean", "stored": true},
    {"name": "store", "type": "location"}
  ]
}'
```

5. Bi kaç belgeyi indekleyelim

```sh
# tek bir belgeyi indeksleyelim
curl --request POST \
  --url 'http://localhost:8983/api/collections/techproducts/update' \
  --header 'Content-Type: application/json' \
  --data '  {
    "id" : "978-0641723445",
    "cat" : ["book","hardcover"],
    "name" : "The Lightning Thief",
    "author" : "Rick Riordan",
    "series_t" : "Percy Jackson and the Olympians",
    "sequence_i" : 1,
    "genre_s" : "fantasy",
    "inStock" : true,
    "price" : 12.50,
    "pages_i" : 384
  }'
```

Aynı istekte birden fazla belge indekslenebilir:

```sh
curl --request POST \
  --url 'http://localhost:8983/api/collections/techproducts/update' \
  --header 'Content-Type: application/json' \
  --data '  [
  {
    "id" : "978-0641723445",
    "cat" : ["book","hardcover"],
    "name" : "The Lightning Thief",
    "author" : "Rick Riordan",
    "series_t" : "Percy Jackson and the Olympians",
    "sequence_i" : 1,
    "genre_s" : "fantasy",
    "inStock" : true,
    "price" : 12.50,
    "pages_i" : 384
  }
,
  {
    "id" : "978-1423103349",
    "cat" : ["book","paperback"],
    "name" : "The Sea of Monsters",
    "author" : "Rick Riordan",
    "series_t" : "Percy Jackson and the Olympians",
    "sequence_i" : 2,
    "genre_s" : "fantasy",
    "inStock" : true,
    "price" : 6.49,
    "pages_i" : 304
  }
]'
```

Belgeleri içeren bir dosya aşağıdaki şekilde indekslenebilir:

```sh
curl -H "Content-Type: application/json" \
       -X POST \
       -d @example/exampledocs/books.json \
       --url 'http://localhost:8983/api/collections/techproducts/update?commit=true'
```

6. Değişikleri İşleyelim(Commit)

Belgeler bir koleksiyona indekslendikten sonra, arama için hemen kullanılabilir olmazlar. Bunların aranabilir olması için bir commit işlemi (OpenSearch vb. diğer arama motorlarında refresh olarak da adlandırılır) gereklidir. Otomatik taahhütler kullanılarak taahhütler periyodik aralıklarla aşağıdaki gibi zamanlanabilir.

```sh
curl -X POST -H 'Content-type: application/json' \
     -d '{"set-property":{"updateHandler.autoCommit.maxTime":15000}}' \
     http://localhost:8983/api/collections/techproducts/config
```
7. Bazı Temel arama sorguları yapın

```sh
curl 'http://localhost:8983/solr/techproducts/select?q=name%3Alightning'
```

8. Temizleme

Bu eğitim boyunca çalışırken, Solr'u durdurmak ve ortamı başlangıç noktasına geri döndürmek isteyebilirsiniz. Aşağıdaki komut satırı Solr'u durduracak ve Alıştırma 1'de oluşturulan iki düğümün her biri için dizinleri kaldıracaktır:

```sh
bin/solr stop --all && rm -Rf example/cloud/
```
