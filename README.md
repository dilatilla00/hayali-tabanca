# Hayali Tabanca 🔫

Telefon kamerasıyla oynanan, davet kodlu, gerçek zamanlı lazer-tag oyunu.
Telefonunu tabanca gibi tut, arkadaşına nişan al, ekrana dokun.

**Oyna:** https://dilatilla00.github.io/hayali-tabanca/

## Telefona kurulum
- **iPhone (Safari):** Linki aç → Paylaş → **Ana Ekrana Ekle**
- **Android (Chrome):** Linki aç → ⋮ → **Uygulamayı yükle** / **Ana ekrana ekle**

## Nasıl oynanır
1. Adını yaz, arka kamerayla tişört rengini kaydet.
2. Biri **Yeni oda kur** der, 4 haneli davet kodunu / QR'ı paylaşır.
3. Diğerleri kodu girip **Katıl** der (davet linkiyle gelince kod hazır gelir).
4. Nişangâh bir insanın üstündeyken ekrana dokun. Gövde rengi kayıtlı oyuncuyla eşleşirse isabet!
   4 isabet = vurulma, 5 sn sonra yeniden doğarsın.

Herkes birbirinden belirgin farklı, düz renkli tişört giyerse en iyi sonuç alınır.

## Teknik
- Sunucu yok: telefonlar WebRTC ile doğrudan bağlanır (PeerJS). Odayı kuran telefon oyunu yönetir;
  oda sahibi uygulamayı kapatırsa oda kapanır.
- İnsan algılama: TensorFlow.js COCO-SSD, tamamen telefonda çalışır; kamera görüntüsü hiçbir yere gönderilmez.
