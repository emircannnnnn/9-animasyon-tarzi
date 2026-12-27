# 9 animasyon tarzı · Claude skill paketi

![Dokuz tarz](onizleme.jpg)

**[Hepsini tek zip olarak indir](https://github.com/emircannnnnn/9-animasyon-tarzi/raw/main/9-animasyon-tarzi-skill.zip)**

`skills/` içindeki her klasör bir tarz. Konu sana ait: siten, uygulaman, sunumun ya da videon hangi konudaysa tarz ona giydirilir. Yalnız görüntü ve hareket var, ses yok.

| Skill | Tarz | En çok nerede işe yarar |
|---|---|---|
| `/ink-doodle` | Elle çizilmiş çöp adam | 404 sayfası, eğitim, komik anlatım |
| `/neon-silhouette` | Gün batımında siluet | Giriş bölümü, etkinlik, podcast |
| `/blue-grid` | Kesiti alınmış teknik çizim | "Nasıl çalışır" anlatımı |
| `/pov-doodle` | "Senin hayatın" karalaması | Sosyal video, süreç anlatımı |
| `/space-sim` | Gerçek gibi uzay | Site arka planı, bilim |
| `/flat-office` | Düz vektör iş hikâyesi | Sunum, rapor, şirket sitesi |
| `/red-relief` | Kırmızıya boyanan harita | Tarih, rota, lojistik |
| `/glow-world` | İçi açılan parlak dünya | Uygulama ve ürün tanıtımı |
| `/x-ray-3d` | Röntgen gibi saydam sahne | Panel, mimari, veri merkezi |

## Claude Code'da kurulum

1. Zip'i aç.
2. İstediğin tarzın klasörünü kopyala:
   - bütün projelerinde kullanmak için: `~/.claude/skills/` (Windows'ta `C:\Users\ADIN\.claude\skills\`)
   - tek projede kullanmak için: projenin içindeki `.claude/skills/`
3. Claude Code'u yeniden aç ve yaz:

```
/ink-doodle Sitemin 404 sayfasını yap
```

## Kullanım örnekleri

```
/blue-grid Ürün sayfama "nasıl çalışır" bölümü ekle
/flat-office Sunumun ikinci slaytını canlandır
/red-relief İstanbul'dan Van'a giden kargonun yolunu göster, kare video
/glow-world Uygulamamın karşılama ekranını yap
```

Her klasörde `SKILL.md` (tarzın kuralları) ve `ornek.html` (tarayıcıda açılan çalışan örnek) var.
Sonuç her seferinde biraz farklı çıkar. Beğenmediğin yeri Claude'a söyleyip düzelttirebilirsin.

@emirtruvax
