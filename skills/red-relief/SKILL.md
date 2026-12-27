---
name: red-relief
description: "Herhangi bir projeye karanlık kabartma harita tarzını uygular: kaya gibi 3D arazi, parlayan sınır, yayılan kırmızı, çizilen rota. Tarih, haber, lojistik, seyahat, bölge anlatımı için kullan."
---

# Red Relief · kırmızıya boyanan harita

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

- Deniz ve boşluk simsiyah, üstünde ince gri ızgara; uzakta kaybolur.
- Kara üç boyutlu, koyu gri kaya gibi. Yandan gelen ışık dağları ortaya çıkarır.
- Kamera yukarıdan eğik bakar.
- Önemli bölgenin kenarı parlar; sınır beyaz kesikli çizgidir.
- Yer adı elle yazılmış beyaz harflerle doğrudan haritanın üstündedir. Bilgi, krem rengi eski bir kartta durur.

## Palet

Boşluk `#000000` · ızgara `#6b6b6b` · kaya `#0b0b0b` → `#4a4848` · yazı ve sınır `#ffffff` · kart `#e9e5da`, mürekkebi `#24211c` · **vurgu** `#ff1c14`, kenarı `#ff4a30`

## Hareket

- Kamera çok yavaş süzülür.
- Renk bir noktadan başlar, pürüzlü bir kenarla bölgeye yayılır.
- Kart yukarıdan düşer, hafif eğik yerleşir. Rota ucundaki okla ilerler.

## İmza anı

Merkez noktası yanar, **vurgu** rengi bölgenin tamamını kaplar, kart düşer, oradan hedefe parlak bir yol çizilir.

Konuya göre uyarla: kargoda depodan şehre rota, gezide duraklar, haberde yayılan olay, şirkette hizmet verilen iller. Coğrafya yoksa konuyu ada ve bölgelere benzet.

## Yapma

- Kıyıyı ve şehirlerin yerini gelişigüzel çizme; bildiğin enlem-boylamla yerleştir, yaklaşıksa söyle.
- Emin olmadığın tarih, sınır ya da ölüm sayısı yazma.
- İkinci bir parlak renk ekleme; taraflar gerekiyorsa biri kırmızı, öteki beyaz.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
