---
name: x-ray-3d
description: "Herhangi bir projeye saydam röntgen 3D tarzını uygular: mavi hologram yapılar, tek kırmızı kahraman, teknik etiket. Lojistik, mimari, güvenlik, veri merkezi, panel için kullan."
---

# X-Ray 3D · röntgen gibi saydam sahne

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

- Zemin neredeyse siyah lacivert, üstünde soluk yer ızgarası.
- Bütün yapılar saydam mavi hacim ve açık mavi kenar çizgisidir; içleri ve arkaları görünür.
- Kamera yukarıdan çapraz bakar.
- **Tek** nesne kırmızıdır: izlenen şey odur.
- Etiketler ince beyaz çizgiyle bağlı, eşit genişlikli yazıyla; altında küçük durum ya da saat.

## Palet

Zemin `#01060d` → `#07243f` · hacim `#2f8fee` (%25-40 saydam) · kenar `#8fd6ff` · ikinci yazı `#a9d6f5` · yazı `#ffffff` · **vurgu** `#ff3522`, kenarı `#ffb4a6`

## Hareket

- Kamera yavaşça döner.
- Yapılar yerden yukarı çizilerek kurulur.
- Kırmızı nesne yumuşak hızlanıp yavaşlar, arkasında sönen ışık izi bırakır.

## İmza anı

Kırmızı nesne sahneye girer, yapıların **içinden görünerek** yerine yanaşır; varınca etiketler sırayla açılır.

Konuya göre uyarla: veri merkezinde sorunlu sunucu, binada yangın çıkışı, depoda paket, vücutta incelenen organ, panelde seçili kayıt.

## Yapma

- İkinci kırmızı nesne koyma.
- Hacimleri dolu renkle kapatma, saydamlık şart.
- Gerçek veri yoksa ölçüm gibi duran rakam yazma; örnekse "örnek" de.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
