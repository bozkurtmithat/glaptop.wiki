# NVLink nedir?


Bir CPU'daki onlarca çekirdeğe kıyasla tek bir GPU çipindeki binlerce hesaplama çekirdeği ile bir GPU, büyük miktarda bilimsel veriyi hızlıca işleyebilir. Bir CPU'dan yaklaşık 10 kat daha hızlıdır.

GPU performansı hızla artarken, GPU'lara veri besleyen boru buna ayak uyduramadı. Günümüzde süper bilgisayarlar, GPU'ları CPU'lara bağlamak için PCI Express adı verilen bir teknolojiye güveniyor. Bu, şu anda kullandığınız masaüstü ve dizüstü bilgisayarlarda bulabileceğiniz bir teknoloji. Hızlı ama yeterince hızlı değil.

NVLink, NVIDIA tarafından geliştirilen yüksek hızlı bir ara bağlantı (interconnect) teknolojisidir. Temel olarak, birden fazla GPU'nun veya GPU ile diğer bileşenlerin (örneğin CPU veya bellek) birbirleriyle çok daha hızlı ve verimli bir şekilde iletişim kurmasını sağlar. Yine Nvidia'nın teknolojisi olan SLI(Scalable Link Interface)'dan farklı olarak, NVLink yalnızca grafik performansını artırmakla sınırlı kalmaz; aynı zamanda yapay zeka, derin öğrenme, bilimsel simülasyonlar gibi yüksek performanslı bilgi işlem (HPC) alanlarında veri aktarımını optimize etmek için kullanılır.

Dünyanın ilk yüksek hızlı GPU ara bağlantısı olan NVLink, daha hızlı bir alternatif sunuyor. NVLink, verilerin GPU'lar ve CPU'lar arasında bugünkünden 5 ila 12 kat daha hızlı hareket etmesini sağlayacak. Yollar 4 şeritten 20 şeride çıkarsa Istanbul'daki otoyol tıkanıklığına ne olacağını hayal edin.

NVLink, sunucu tasarımında daha fazla esneklik sağlamak için CPU'ların ve GPU'ların yeni yollarla bağlanmasını sağlar. NVLink ayrıca PCI Express'e göre çok daha enerji verimlidir.

|Ara Bağlantı | İletim Oranı | Şerit veya NVLink Başına Etkin yük oranı | Azami Şerit Uzunluğu | Toplam NVLink Bağlantı | Toplam Bant Genişliği (PCIe x16 veya NVLink) | Tasarımı Gerçekleyen |
| - | - |- | - | - | - | - |
|PCIe 3.x| 8 GT/s | 0,99 GB/sn | 50 cm (20 inç) | -| 31,51 GB/sn | [Pascal](https://en.wikipedia.org/wiki/Pascal_(microarchitecture)) , [Volta](https://en.wikipedia.org/wiki/Volta_(microarchitecture)) , [Turing](https://en.wikipedia.org/wiki/Turing_(microarchitecture))|
|PCIe 4.0| 16 GT/s | 1,97 GB/sn	| 20–30 cm (8–12 inç) |-| 63.02 GB/s |	[Xavier](https://en.wikipedia.org/wiki/Tegra#Xavier) , [Ampere](https://en.wikipedia.org/wiki/Ampere_(microarchitecture)) ve [POWER9'da](https://en.wikipedia.org/wiki/POWER9) Volta |
|PCIe 5.0| 32 GT/sn| 3,94 GB/sn|-|126.03 GB/s| [Huni](https://en.wikipedia.org/wiki/Hopper_(microarchitecture)) |
|PCIe 6.0| 64 GT/s| 7,56 GB/sn| -| 242 GB/s| [Blackwell](https://en.wikipedia.org/wiki/Blackwell_(microarchitecture))|
|NVLink 1.0| 20 GT/s | 20 GB/s|	-|4| 160 GB/s| [Pascal](https://en.wikipedia.org/wiki/Pascal_(microarchitecture)) , [GÜÇ8+](https://en.wikipedia.org/wiki/POWER8)|
|NVLink 2.0| 25 GT/s| 25 GB/s| -|6 | 300 GB/s| [Volta](https://en.wikipedia.org/wiki/Volta_(microarchitecture)) , [GÜÇ9](https://en.wikipedia.org/wiki/POWER9)|
|NVLink 3.0| 50 GT/s | 25 GB/s |-|12| 600 GB/s|	[Amper](https://en.wikipedia.org/wiki/Ampere_(microarchitecture))|
|NVLink 4.0| 50 GT/sn | 25 GB/s |-|18|900 GB/s|	[Hopper](https://en.wikipedia.org/wiki/Hopper_(microarchitecture)) , [Nvidia Grace](https://en.wikipedia.org/wiki/Nvidia_Grace)|
|NVLink 5.0| 100 GT/s| 50 GB/s |-| 18| 1800 GB/s|	[Blackwell](https://en.wikipedia.org/wiki/Blackwell_(microarchitecture)) , [Nvidia Grace](https://en.wikipedia.org/wiki/Nvidia_Grace)|

**NVLink'in Temel Özellikleri ve Avantajları:**

-   **Yüksek Bant Genişliği:**
    -   NVLink, geleneksel PCIe (Peripheral Component Interconnect Express) veri yoluna kıyasla önemli ölçüde daha yüksek bant genişliği sunar. Bu, GPU'lar arasında çok büyük miktarda verinin çok hızlı bir şekilde aktarılmasını sağlar.
-   **Doğrudan GPU-GPU İletişimi:**
    -   NVLink, GPU'ların birbirleriyle doğrudan iletişim kurmasını sağlayarak işlemci (CPU) darboğazlarını azaltır. Bu, özellikle yapay zeka, derin öğrenme ve yüksek performanslı bilgi işlem (HPC) gibi yoğun veri gerektiren iş yükleri için önemlidir.
-   **Ölçeklenebilirlik:**
    -   NVLink, birden fazla GPU'nun tek bir birleşik sistem gibi çalışmasını sağlayarak ölçeklenebilirliği artırır. Bu, büyük ve karmaşık yapay zeka modellerinin daha hızlı eğitilmesine ve daha karmaşık simülasyonların daha hızlı çalıştırılmasına olanak tanır.
-   **NVSwitch:**
    -   NVIDIA, NVSwitch adı verilen bir çip kullanarak, çoklu GPU sistemlerinde NVLink bağlantılarını yönetir. Bu, GPU'lar arasında daha karmaşık ve verimli bir ağ oluşturulmasını sağlar.



>**TSMC**, Taiwan Semiconductor Manufacturing Company (Tayvan Yarı İletken Üretim Şirketi) anlamına gelir. Dünyanın en büyük ve önde gelen yarı iletken dökümhanelerinden (foundry) biridir. TSMC, kendi markası altında ürün satmak yerine, NVIDIA, AMD, Apple, Qualcomm gibi şirketler için çip üretimi yapar. Örneğin, NVIDIA’nın GPU’ları (Pascal, Volta, Ampere, Hopper, Ada Lovelace gibi) genellikle TSMC’nin tesislerinde üretilir ve bu çiplerin üretim süreci (örneğin, 16 nm, 12 nm, 4 nm) TSMC’nin teknolojisine dayanır.


> "Scalable Link Interface" (SLI), NVIDIA'ya özgü bir teknolojidir. NVIDIA tarafından geliştirilen bu sistem, birden fazla grafik işlem birimini (GPU) birleştirerek grafik performansını artırmayı amaçlar. SLI, özellikle oyun ve yüksek grafik gereksinimleri olan uygulamalarda daha yüksek kare hızları ve daha iyi görsel kalite elde etmek için kullanılır. Temel olarak, iki veya daha fazla NVIDIA grafik kartını özel bir köprü (SLI Bridge) ile birbirine bağlayarak paralel çalışmasını sağlar.
>
>SLI'nın çalışma prensibi, iş yükünü GPU'lar arasında bölüştürmektir. Örneğin, bir kareyi işlemek için ekranın farklı bölümleri farklı GPU'lar tarafından render edilebilir (Split Frame Rendering - SFR) ya da her GPU bir sonraki kareyi işleyebilir (Alternate Frame Rendering - AFR). Bu, teoride performansı katlayabilir, ancak pratikte uygulama ve oyunların SLI desteğine bağlıdır.
>AMD'nin benzer işi yapan teknolojisi "CrossFire"'dır.


