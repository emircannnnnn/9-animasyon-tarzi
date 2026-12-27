---
name: space-sim
description: "Herhangi bir projeye uzay simülasyonu tarzını uygular: siyah boşluk, bükülen ışık, sıcak gaz, belgesel yazısı. Site arka planı, giriş, bilim videosu, kapak için kullan."
---

# Space Sim · gerçek gibi uzay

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

- Zemin gerçekten siyah. Yıldızlar az, küçük ve soluk; eşit dağılmaz.
- Tek bir dev gök cismi vardır, gerisi boşluktur.
- Işık tek kaynaktan gelir. Parlak yer beyaza kaçar, kenarda turuncu ya da maviye düşer.
- Hacim ve ışık parça gölgelendiriciyle (WebGL) hesaplanır; çizim ya da ikon gibi durmaz.
- Yazı küçük, ince, altta; belgesel alt yazısı gibi.

## Palet

Boşluk `#000000` · yıldız `#ffd2a8` `#ffffff` · sıcak gaz `#ffcc75` → `#ff7326` → `#ff420d` · yazı `#e9e2d8` · **vurgu** yalnız gazın ya da ışığın rengi

## Hareket

- Her şey ağır ve büyüktür: yavaş döner, yavaş yaklaşır.
- Gaz içeride hızlı, dışarıda yavaş akar.
- Yazı harf harf belirir, sonra durur.

## İmza anı

İki gök cismi birbirine yaklaşır ve biri ötekini etkiler: gaz şerit hâlinde çekilir, gezegenin gölgesi yıldızı kapatır ya da ışık bükülür.

Konuya göre uyarla: site arkasında cismi kenara al ve yazı tarafını boş bırak, üründe nesneyi gezegen gibi aydınlat, sunumda her slaytta kamera biraz daha yaklaşsın.

## Yapma

- Renkli bulutsu, bol parıltı, mercek parlaması doldurma.
- Bilimsel olarak bilmediğin süre, uzaklık ya da kütle yazma.
- Sayfa arkasında tam çözünürlükte sürekli çalıştırma: yarı çözünürlükte çiz, görünmeyince durdur.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
