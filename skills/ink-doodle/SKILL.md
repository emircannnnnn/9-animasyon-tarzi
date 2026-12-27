---
name: ink-doodle
description: "Herhangi bir projeye elle çizilmiş çöp adam tarzını uygular: titrek kalem çizgisi, düz renk, komik anlatım. Site, video, sunum, 404 sayfası, ikon için kullan."
---

# Ink Doodle · elle çizilmiş çöp adam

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

- Koyu, tek kalınlıkta kalem çizgisi (1080 genişlikte 5-6 px). Köşeler yuvarlak, hiçbir çizgi cetvelle çekilmiş gibi düz değil.
- İçler düz renk. Degrade, gölge ve parlama yok.
- Kahraman çöp adam: kocaman yuvarlak beyaz kafa, çizgi gövde, kol ve bacak. Duygu göz, kaş ve ağızdan okunur.
- Mekân üç dört nesneyle anlatılır (ağaç, bank, tabela, yol). Boşluk bol.
- Yazı elle yazılmış gibi, beyaz tabela ya da kağıt üstünde.

## Palet

Kalem `#17140f` · gök `#a3dcec` · yaprak `#619a4b` · çim `#6fa851` · tahta `#b9773f` · kaldırım `#d5cdc6` · yol `#78858c` · kağıt `#fffdf6` · **vurgu** `#ea2a1f`

## Hareket

- Bütün çizgiler saniyede 8 kez hafifçe yeniden çizilir (1-2 px titreme), nesneler ise akıcı hareket eder.
- Yeni gelen şey zıplayarak girer: hedefi biraz aşar, yerine oturur.
- Karakter hiç donmaz: göz kırpar, hafif sallanır.

## İmza anı

Sahneyi bir şey karıştırır (rüzgâr, kalabalık, gürültü), ortalık uçuşur. Sonra konunun nesnesi zıplayarak girer ve üstüne kalın **vurgu** kalemiyle işaret çizilir: çarpı, tik, daire ya da ok.

Konuya göre uyarla: hata sayfasında kaybolan karakter ve çarpılanan tabela, ürün sayfasında eski yöntemin üstüne çarpı, eğitimde doğru cevabın etrafına daire.

## Yapma

- Pürüzsüz, hazır ikon gibi çizgi kullanma.
- Kahramana ayrıntılı yüz, parmak ya da kıyafet kıvrımı ekleme.
- Bir karede üçten fazla olay anlatma.
- Ses, müzik ya da efekt ekleme; bu skill yalnız animasyon tarzını kurar.

## Bitirmeden kontrol et

- Uzaktan bakınca tarz hemen tanınıyor mu? Özün her maddesi görünüyor mu?
- Yazılar taşmıyor, üst üste binmiyor, küçük ekranda okunuyor mu?
- Dış görsel ve internet olmadan çalışıyor mu? Hareketi azaltmak isteyenler (`prefers-reduced-motion`) için durağan hâli var mı?
- Bilmediğin rakamı, tarihi ya da bilgiyi yazmadın, değil mi?

`ornek.html` bu tarzda yapılmış çalışan bir sahnedir. Çizim tekniğine bakmak için oku; konusunu ve yazılarını kopyalama.
