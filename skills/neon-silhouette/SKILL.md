---
name: neon-silhouette
description: "Herhangi bir projeye sinematik siluet tarzını uygular: gün batımı ışığı, simsiyah figür, neon kenar, film greni. Giriş bölümü, video, kapak, sunum için kullan."
---

# Neon Silhouette · akşam ışığında siluet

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

- Sahne karanlıktır, tek bir büyük ışık kaynağı vardır: pencere, ekran, kapı ya da gökyüzü. İçinde mordan turuncuya geçiş.
- Figürler simsiyah. Yüzde yalnız iki beyaz göz, üstte tek renk kıyafet.
- Işığa bakan kenarlarda ince, parlayan turuncu çizgi.
- İkinci küçük ışık (lamba, telefon) havada koni çizer, içinde toz süzülür.
- Önde bulanık koyu bir nesne derinlik verir. Üstte hafif film greni, kenarlarda karartma.

## Palet

Oda `#2a1a3a` `#191230` · gökyüzü `#3a2f78` → `#c0628c` → `#f58a68` → `#ffc06a` · siluet `#050308` · lamba `#fff3d6` · göz `#f6f0e4` · **vurgu** ve kenar ışığı `#ff7a45`

## Hareket

- Kamera çok yavaş yaklaşır (6 saniyede %2-3).
- Toz süzülür, uzaktaki pencereler titrer, figür nefes alır.
- Tek hızlı hareket imza anıdır; öncesi ve sonrası sakindir.

## İmza anı

Bir şey "tık" diye değişir (saat bir dakika atlar, ekran yanar, kapı açılır). Figürün gözleri büyür ve doğrudan bize bakar. Başlık harf harf ışıklanır.

Konuya göre uyarla: giriş bölümünde ekran yanar ve başlık belirir, etkinlik afişinde kapı açılır, geri sayımda rakam döner.

## Yapma

- Figüre ağız, burun ya da yüz ayrıntısı çizme.
- Her yeri parlatma; neon yalnız kenarlarda ve ışık kaynağında.
- Uzun metni karanlık sahnenin üstüne düz koyma, altına sakin bir alan bırak.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
