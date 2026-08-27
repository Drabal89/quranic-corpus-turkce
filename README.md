# Quranic Corpus — Türkçe

corpus.quran.com sayfalarının İngilizce arayüzünü klasik nahiv terminolojisiyle
Türkçeleştiren bir Chrome eklentisi. Her kelimenin dilbilgisi çözümünü, ayetin
i'rabını ve Türkçe mealini aynı sayfada gösterir.

## Kimler için?

- Medrese talebeleri
- Arapçasını geliştirmek isteyenler
- İngilizce bilmeyenler ya da klasik terminolojiyi tercih edenler

## Neler gösterir?

Eklenti, corpus.quran.com'un kelime ve ayet sayfalarına şu katmanları ekler:

- **Kelime çözümü (Türkçe):** Her kelimenin morfolojik açıklaması klasik nahiv
  terimleriyle — merfû, mansûb, mecrûr, mâzî, muzâri gibi.
- **Kelime meali (Türkçe):** Her kelimenin Türkçe anlamı, çeviriyazının altında.
- **Kısa i'rab (harekesiz, yeşil):** Ayetin özet i'rabı.
- **Ayrıntılı i'rab (harekeli, renkli):** Ayetin kelime kelime tam i'rabı.
- **Türkçe meal:** Elmalılı Hamdi Yazır meali, İngilizce mealin hemen altında.

Ayrıca sayfayı sadeleştiren yardımcı özellikler: sol menüyü daraltıp
genişletme ve sayfa altındaki yorum/tartışma bloklarını gizleme.

## Kurulum

1. `chrome://extensions` adresini aç
2. Sağ üstten **Geliştirici modu**'nu aç
3. **Paketlenmemiş öğe yükle** → bu klasörü seç
4. corpus.quran.com'da bir sayfa aç — katmanlar otomatik görünür

Çalıştığı sayfalar:
- `wordbyword.jsp?chapter=1&verse=1` (ayet bazlı)
- `wordmorphology.jsp?location=(1:1:1)` (kelime bazlı)

## Ayarlar

Araç çubuğundaki eklenti simgesine tıklayınca açılan panelden beş özelliğin
her biri ayrı ayrı açılıp kapatılır:

| Ayar | Ne yapar |
|---|---|
| Kısa İ'rab | Ayetin kısa (harekesiz) yeşil i'rabını gösterir |
| Ayrıntılı İ'rab | Ayetin ayrıntılı (harekeli, renkli) i'rabını gösterir |
| Türkçe Meal | Elmalılı Hamdi Yazır mealini gösterir |
| Menü Daralt/Genişlet | Sol menüye daraltma/genişletme butonu ekler |
| Yorumları Gizle | See Also, mesajlar ve ses oynatıcı bloklarını gizler |

Meal, iki i'rab ve yorum gizleme ayarları **sayfa yenilenmeden anında**
uygulanır. Menü ayarı değişince açık corpus.quran.com sekmeleri tazelenir.
"Varsayılan ayarlar" butonu hepsini açık haline döndürür.

Panelin altındaki **Hakkında** bağlantısı, eklentinin ne yaptığını ve
verilerin nereden alındığını özetler.

## Veriler nereden elde edildi?

- **Kısa harekesiz i'rab:** *el-Müctebâ min Müşkili İ'râbi'l-Kur'ân* —
  Ahmed b. Muhammed el-Harrât. ketabonline.com (kitap 6568) üzerinden derlendi.
- **Harekeli ayrıntılı i'rab:** *İ'râbü'l-Kur'âni'l-Kerîm* — Ahmed Ubeyd
  ed-Da'âs, Ahmed Muhammed Hamîdân, İsmâîl Mahmûd el-Kâsım. surahquran.com
  i'rab sayfalarından, HTML arayüzü işlenerek elde edildi.
- **Kelime meali:** QUL (Quranic Universal Library, qul.tarteel.ai) kelime
  kelime Türkçe çeviri kaynağından derlendi.
- **Ayet meali:** Elmalılı Hamdi Yazır Kur'an meali.
- **Dilbilgisi terimleri:** Anlık çeviri için 44 maddelik kısaltma sözlüğü ve
  1016 maddelik klasik nahiv terminoloji sözlüğü oluşturuldu.

Tüm veriler eklentiye çevrimdışı gömülüdür; sayfa açıldığında yerelden okunur,
dışarıya veri gönderilmez.
