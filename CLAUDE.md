# KediStat — proje notları

OpenWrt için sade trafik sayacı (LuCI + ucode + shell). Repo: sabanvurgun03-ui/kedistat. KediRay'in Trafik sayfasının VPN'siz kardeşi: orada yapılan değişiklik buraya da uygulanır, VPN'e özel özellik eklenmez.

- Derleme: `python3 tools/build.py` (kedistat-install.sh ve sha256sums üretir).
- Sürüm 1.0.1'de kalır; küçük değişiklikler modeme commit kimliğiyle (`rev`) ulaşır.

## Yapılanlar (yeniden eskiye)
- 2027-01-01: Yedekten geri yükleme düzeltildi: 64 KB'tan büyük yedek yazılamıyordu (`writeBig` parça parça yazar), geri yükledikten sonra cihazların modem açılışından beri birikimi bugüne bir daha ekleniyordu (şimdiki sayaçlar başlangıç yazılır), cihaz adındaki Türkçe harfler bozuluyordu. Modemde doğrulanmadı.
- 2027-01-01: **Verileri sıfırla** düğmesi (iki onay, KediRay 1.35.0 ile aynı). Kurulum betiği her güncellemede KediRay geçmişini `import` ediyor; `reset` damgası varsa aktarmaz, yoksa silinen veri geri gelirdi. Modemde doğrulanmadı.
- 2027-01-01: "GitHub'a ulaşılamadı" (kullanıcı ekran görüntüsü): GitHub istekleri yalnız doğrudan hattan gidiyordu. `ghcurl`: KediRay kuruluysa önce onun SOCKS girişi (yalnız indirme yolu), sonra doğrudan. Başarısız denetim artık saklanmaz. Sahte SOCKS ile denendi; sebep ve düzeltme modemde doğrulanmadı.
- 2027-01-01: "Toplam" bölümüne **Son 1 yıl** kutusu (`traffic.uc` report → `year {r,t,from,full}`); günlük kova 100 → 400 gün. Sahte veride ve Chromium'da denendi; modemde doğrulanmadı.
