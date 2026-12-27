---
name: glow-world
description: "Herhangi bir projeye parlak fantastik dünya tarzını uygular: mor uzay, izometrik platform, ışıkla açılan nesne. Uygulama tanıtımı, ürün çıkışı, oyun, giriş ekranı için kullan."
---

# Glow World · içi açılan parlak dünya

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

- Laciverttan mora derin uzay, yanıp sönen yıldızlar, süzülen taşlar.
- Eşkenar açıdan (izometrik) mor karolu platform, ortasında yuvarlak kaide.
- Kaidenin üstünde tek büyük nesne süzülür. Yüzeyleri ayrı tonda, kenarları ince ve parlak.
- Dışı soğuk ya da pembe, **içi sıcak sarıdır**: değer içeridedir.
- Önde koyu, büyük kaya ya da bitki siluetleri kadrajı kapatır.

## Palet

Uzay `#120a45` → `#3a1a9c` · platform `#4b34cf` `#2a1a96` · nesne `#ff8fd0` `#f562b6` `#a32481` · enerji `#5af4ff` · iç ışık `#fffbe0` → `#ffc413` → `#ff7a1c` · **vurgu** nesnenin dış rengi

## Hareket

- Nesne ve taşlar yavaşça inip çıkar, hiçbiri aynı anda değil.
- Enerji kablolardan kaideye akar.
- Açılmadan önce kısa bir gerilim: çatlak ışıkla ilerler.

## İmza anı

Nesne ışıkla çatlar, yarıları yana açılır, içinden sarı ışık, huzmeler ve kıvılcımlar yayılır. En son küçük koyu etikette adı çıkar.

Konuya göre uyarla: uygulamada logo ya da hediye kutusu açılır, ürün çıkışında paket, eğitimde kitap. Nesneyi konudan seç, kristal şart değil.

## Yapma

- Birden çok kahraman nesne koyma.
- Işığı baştan verme; açılana kadar sahne sakin kalsın.
- Yazıyı parlayan bölgenin üstüne koyma.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
