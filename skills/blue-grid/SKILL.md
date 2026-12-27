---
name: blue-grid
description: "Herhangi bir projeye teknik çizim tarzını uygular: mavi ızgara, kesiti alınmış 3D nesne, akan çizgiler, ince etiketler. Ürün anlatımı, \"nasıl çalışır\" bölümü, video için kullan."
---

# Blue Grid · bir şey nasıl çalışır

İstek: $ARGUMENTS
(Boşsa konuşmadaki son isteği kullan.)

Bu bir **tarz**: konuyu değil, görünüşü ve hareketi belirler. Konuyu, metni ve ölçüyü istekten ve projeden al.

## Önce projeye bak

1. Klasörde proje varsa ne ile yazıldığını, renk ve yazı düzenini, ölçüyü ve dilini oku. Aynı araçlarla, projenin dosya düzenine uyarak ekle. Yeni paket gerekiyorsa önce sor.
2. İstenmeyen yere dokunma. Mevcut metinler, bağlantılar ve sayfalar çalışmaya devam etsin.
3. Proje yoksa tek bir HTML dosyası yaz. Ölçü söylenmediyse dikey 1080x1920, 6 saniyelik döngü.
4. Projenin kendi marka rengi varsa **vurgu** renginin yerine onu koy, geri kalan paleti koru.

| Nerede | Nasıl uygula |
|---|---|
| Web sayfası, uygulama | Sahne bir bölümün arkası ya da görseli olur. Üstündeki yazı rahat okunur, telefonda da sığar |
| Video, Reels | Her kare zamandan hesaplanır, böylece kare kare dışa aktarılabilir |
| Sunum | Slayt başına tek sahne, tek hareket, bol boşluk |
| Kapak, afiş, ikon | Büyük olayın en güçlü anını tek kare çiz |

## Tarzın özü

- Zemin koyu mavi teknik çizim kağıdı: ince ve kalın ızgara, ortası biraz aydınlık.
- Nesne ortada, üç boyutlu, beyazdan açık maviye. Işık sol üstten gelir, parçalar gölgeyle ayrılır.
- Dış kabuğun bir dilimi kesiktir; asıl iş içeride görünür.
- Tek sıcak renk akıştır: hava, su, elektrik, para, veri. Ne akıyorsa turuncu çizgidir.
- Etiket: parçada küçük nokta, ince beyaz dirsekli çizgi, büyük harfle kısa ad.

## Palet

Zemin `#0c5bb0` → `#022a66` · ızgara `rgba(150,205,255,.05-.17)` · nesne `#c9d9f5` `#a9c0ea` · kesit yüzü `#9fb6dc` · yazı `#ffffff` · **vurgu** ve akış `#ff8436` · sıcak bölge `#ff2440`

## Hareket

- Dönen parça gerçekten döner; hız birbirine bağlı parçalarda tutarlıdır.
- Akış soldan girer, içeriden geçer, sağdan çıkar.
- Etiket çizgisi önce uzar, yazı sonra belirir. Etiketler sırayla gelir.

## İmza anı

Nesne önce sakin durur. Akış içine girince enerji dönüştüğü yer kırmızı-turuncu parlar ve en fazla dört parçanın adı sırayla açılır.

Konuya göre uyarla: kahve makinesinde su, uygulamada istek ve cevap, şirkette siparişin yolu. Fiziksel olmayan konuda parçaları kutu ve borularla somutlaştır.

## Yapma

- Çalışma sırasını uydurma; emin olmadığın parçayı etiketleme.
- Dörtten fazla etiketi aynı anda gösterme.
- Nesneyi düz ikon gibi bırakma, hacmi ve gölgesi olsun.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
