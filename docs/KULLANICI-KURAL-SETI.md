# Kullanıcı kural seti (Instagram / Reels / Shorts düzenleme)

Kullanıcı kendi çektiği videoyu (konuşmalı, dikey) bu hatla kurgulatır. Aşağıdaki kurallar **her düzenlemede** geçerlidir.
Kullanıcı yeni kural söylerse bu dosyaya ekle.

## Çalışma sırası
1. Kullanıcı ham videoyu ve isteğini verir (kesim, altyazı, ses efekti, kapak vb.).
2. Konuşmayı yazıya çevir; **kesim listesini** (neyi neden keseceksin) ve **storyboard**'u kullanıcıya gönder.
3. **Kurgu yapmadan önce** storyboard, renk paleti ve kapak önerileri (en az 3 seçenek) kullanıcıdan onay alır.
4. Onaydan sonra kurgula, 12 kareli kontrol sayfasına bak, sonra teslim et.
5. Yeni, daha gelişmiş bir yöntem aklına gelirse kullanıcıyla paylaş (kullanıcı bunu açıkça istedi). Kısa yaz.

## Biçim
- Dikey 9:16 (720x1280 ya da 1080x1920). Yazılar Instagram güvenli alanında kalsın (üstte ve altta arayüz payı bırak).
- Türkçe altyazı: kısa satırlar, kelime vurgusu olabilir. Yazıya çevirme hatalarını kullanıcıya kontrol ettir.
- Araç: ffmpeg + HyperFrames (grafik katmanları). Kullanıcı HyperFrames'i istedi; `npx hyperframes@latest doctor` ile kontrol edilir.

## AI slop yasağı (video yapay zekâ ile boğulmasın)
- Parlak mor/mavi gradient, parıltı, "Bu yöntem her şeyi değiştirecek" tarzı boş abartı cümleler YOK.
- Yapay zekâ kalıp cümleleri (`node ai-kalip-kontrol.js <is>`) yeniden yazılır.
- Yüze filtre yok. Müzik yok (kullanıcı özellikle istemedikçe).
- Görsel ve grafikler sade, kullanıcının kendi görüntüsünü öne çıkarır; AI üretimi görsel kullanma.

## Ses
- Seviye -14 LUFS, gerçek tepe <= -1,5 dBTP (`node araclar/ses-denge.js analiz <video>`).
- **Whoosh / swoosh / riser / boom YOK.** Yalnız ince `tik` ya da `din`; en az 1,5 sn arayla, dakikada en çok 6, yalnız anlamlı anlarda (başlık, rakam, bölüm geçişi). Çoğu videoda hiç efekt koymamak daha iyi. Kullanıcı açıkça whoosh isterse o zaman koy.

## Kesim
- Sessizlikleri ve takılmaları keser (`node araclar/medya.js sessizlik <dosya> --rapor` önce ne keseceğini gösterir).
- Konuşmanın anlamını ya da kullanıcının doğal ritmini bozma.

## İçerik doğruluğu
- Fiyat, saat, yol tarifi gibi bilgileri uydurma; kullanıcı vermediyse "doğrula" diye işaretle.
- Yalnız kullanıcının kendi çektiği görüntü. Başkasının videosunu kesip yükleme.

## Teslimde ver
- `uretim/<is>/Videos/<is>.mp4`, altyazı dosyası, kapak seçenekleri, yayın metni (başlık, açıklama, etiketler).
- Kullanıcıya kısa yaz; uzun açıklama yapma.

## Not: planlanan işler
- Kartepe kar sezonu videosu (kullanıcı Trabzon'dan dönünce çekip gönderecek): neler yapılır, nasıl gidilir, ipuçları.
- Kullanıcı Instagram/TikTok'ta beğendiği 4-5 referans videoyu gönderecek; stilleri (yazı tipi, ritim, renk) bu dosyaya eklenecek.
