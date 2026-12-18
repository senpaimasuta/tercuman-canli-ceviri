<p align="center"><img src="gorseller/logo.png" width="520" alt="Tercüman — canlı yayın çevirmeni"></p>

<p align="center">
  <b>Twitch, Kick ve YouTube yayınlarını anında Türkçe altyazıyla izle.</b><br>
  Yayıncının konuşması videonun altında altyazı olarak, sohbet ise yan panelde çevirisiyle akar.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Son sürümü indir</b></a>
</p>

---

## Neler yapar?

- **Canlı altyazı:** Yayıncının konuşmasını bilgisayarında yazıya döker (Whisper) ve Türkçeye çevirir. Konuşma sürerken metin akar, cümle bitince netleşir.
- **Sohbet çevirisi:** Twitch ve Kick sohbetini okur, yabancı dildeki mesajların altına çevirisini yazar. Türkçe yazdığını Japoncaya çevirip sohbete gönderebilirsin.
- **Emote, rozet ve sohbet geçmişi:** Twitch, 7TV, BTTV, FFZ ve Kick emote'ları resim olarak görünür ve çeviriyi bozmaz. Kanala girince son mesajlar hazır gelir; duyuru, baskın, abonelik ve Kick anketleri Türkçe gösterilir.
- **Canlı yayını geri sarma:** Kaçırdığın cümleyi 10 saniye geri alıp tekrar dinle; altyazı da oradan gelir. Canlı yayını duraklatıp sonra kaldığın yerden devam edebilirsin.
- **Sadece ses modu:** Görüntüyü kapat, ekran kartı tamamen ses tanımaya kalsın. Her yayıncının ses seviyesi ayrı hatırlanır.
- **Keşfet:** Ana sayfada takip ettiklerin küçük resimli kartlarla ve dil etiketiyle görünür. Popüler ve Gözat sayfalarında dil seçerek (ör. sadece Japonca) yayın bulursun.
- **Çoklu izleme:** 6 yayına kadar aynı anda izle; tıkladığın yayının sesi ve sohbeti açılır, istersen sadece onu çevirir.
- **İstatistikler:** Ne kadar izlediğin, en çok izlediğin kanallar, çevrilen cümleler ve yeni kelimeler. Sadece senin bilgisayarında tutulur.
- **Takip edilenler:** Twitch hesabını bağla, takip ettiğin kanallardan yayında olanlar solda listelensin. Kick takip listeni de içe aktarabilirsin. Biri yayına başlayınca bildirim gelir.
- **Japonca çalışmak için:** Kanjilerin üstünde okunuş (furigana), cümleye tıklayınca kelime kelime anlam, kelime defteri ve Anki'ye aktarma, çeviriyi geciktiren öğrenme modu.
- **Kayıtlı yayın, klip ve YouTube:** Bağlantıyı yapıştır, ileri-geri sararak çeviriyle izle.
- **Mini oynatıcı:** Yayın köşede, her zaman üstte, altyazısıyla devam eder.
- **Masaüstü modu:** Discord, oyun, tarayıcı... bilgisayarda çalan her konuşmayı ekranın altında çevirir.
- **Türkçe seslendirme:** Çeviriyi sesli okur, okurken yayının sesini kısar.
- **Kendini günceller:** Yeni sürüm çıkınca haber verir, tek tıkla kurar.

## Kurulum

1. [Releases](../../releases/latest) sayfasından **`Tercuman-Kurulum-<sürüm>.exe`** dosyasını indir ve çalıştır.
2. Dosya imzasız olduğu için Windows *"Windows bilgisayarınızı korudu"* diyebilir: **Ek bilgi → Yine de çalıştır**.
3. Kurulum yönetici izni istemez. Başlat menüsüne ve istersen masaüstüne **Tercüman** kısayolu ekler.
4. İlk açılışta **Ayarlar**'dan bir çeviri motoru seç ve **Test et**'e bas.

## Gereksinimler

| | |
|---|---|
| Sistem | Windows 10 / 11, 64 bit |
| Ekran kartı | NVIDIA önerilir (RTX 2060 ve üstü). Kart yoksa ses tanıma işlemcide, daha yavaş çalışır. |
| Çeviri | Aşağıdakilerden biri (her kullanıcı kendi anahtarını girer) |

**Çeviri motorları**

| Motor | Ücret | Not |
|---|---|---|
| **DeepL** | Ücretsiz plan: ayda 500.000 karakter | [deepl.com/pro-api](https://www.deepl.com/pro-api) → DeepL API Free |
| **Claude** | Saatte birkaç sent | En iyi kalite; [platform.claude.com](https://platform.claude.com) → API Keys |
| **Yerel (Ollama)** | Tamamen ücretsiz | [ollama.com](https://ollama.com) kur, sonra `ollama pull translategemma` |

## Gizlilik

- Ses bilgisayarında yazıya dökülür; sadece yazıya dökülmüş metin seçtiğin çeviri servisine gider.
- API anahtarları ve Twitch oturumu Windows Kimlik Bilgisi Yöneticisi'nde, sadece senin bilgisayarında saklanır.
- Kick takip listesi içe aktarılırken açılan pencere hiçbir şey kaydetmez; oturum hemen silinir.
- Twitch girişinde istenen izinler: takip listesini okumak ve senin adına sohbete yazmak.

## Sorun mu var?

Tercüman'da **Ayarlar → Hakkında → Kayıt ve ayar klasörünü aç** ile `ceviri.log` dosyasını bul ve bir [Issue](../../issues) açarak ekle.

---

<sub>Kaynak kod bu depoda yayınlanmıyor; burada sadece kurulum dosyaları ve sürüm notları var.
Kullanılan açık kaynak bileşenler: faster-whisper, Silero VAD, streamlink, yt-dlp, Qt / PyQt6, fugashi + UniDic, genanki, Inter yazı tipi.</sub>
