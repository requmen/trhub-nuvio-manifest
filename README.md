# TR Hub Nuvio

TR Hub ayarlarında bulunan 12 Nuvio kaynağını tek Nuvio eklenti manifestinde bir araya getirir. Her scraper kodu ilgili public fork’un ham dosya URL’sinden yüklenir; İzlelan kaynağı özgün web adresinde bırakılmıştır.

## Nuvio’ya ekleme

Nuvio’da **Ayarlar → Medya → İçerik ve Keşif → Eklentiler** bölümüne şu manifest adresini ekleyin:

`https://raw.githubusercontent.com/requmen/trhub-nuvio-manifest/main/manifest.json`

## Kaynaklar

| Kaynak | Bağlantı | Lisans durumu |
|---|---|---|
| `falsisdev/anthology` | [GitHub fork](https://github.com/requmen/anthology) | GPL-3.0 |
| `patr0nq/nuvioaddons` | [GitHub fork](https://github.com/requmen/nuvioaddons) | Lisans belirtilmemiş |
| `manitux-app/nuvio-plugins` | [GitHub fork](https://github.com/requmen/nuvio-plugins) | Lisans belirtilmemiş |
| `izlelan.com/manifest.json` | [Özgün manifest](https://izlelan.com/manifest.json) | Lisans belirtilmemiş |
| `fmustafayaman/turkish-nuvio` | [GitHub fork](https://github.com/requmen/turkish-nuvio) | GPL-3.0 |
| `ttuloglu/nuvio-tr-plugins` | [GitHub fork](https://github.com/requmen/nuvio-tr-plugins) | Lisans belirtilmemiş |
| `Wiojelt/Nuvio-Addons` | [GitHub fork](https://github.com/requmen/Nuvio-Addons) | Lisans belirtilmemiş |
| `Wekmed/nuvio` | [GitHub fork](https://github.com/requmen/nuvio) | Lisans belirtilmemiş |
| `mooncrown04/nuviotr` | [GitHub fork](https://github.com/requmen/nuviotr) | Lisans belirtilmemiş |
| `pnthancyb/hans-mega` | [GitHub fork](https://github.com/requmen/hans-mega) | Lisans belirtilmemiş |
| `F0Rextasy/bigbullapp-cs` | [GitHub fork](https://github.com/requmen/bigbullapp-cs) | MIT |
| `burhanb3/nuvio-tr-hd` | [GitHub fork](https://github.com/requmen/nuvio-tr-hd) | MIT |

## İçerik ve doğrulama notları

- Manifestte 330 scraper kaydı bulunur. Aynı scraper kimlikleri kaynak repo önekiyle benzersizleştirilmiş; aynı görünen adlar kaynak adıyla etiketlenmiştir.
- `!RareFilm` kaydı eklenmedi: upstream manifesti `providers/rarefilm.js` dosyasını gösteriyor, fakat bu dosya repo ağacında bulunmuyor ve URL 404 dönüyor.
- `MoOnCrOwN M3U` dosya yolu, upstream manifestteki artık geçersiz `eklentiler/M3U/ListM3u.js` yerine forkta doğrulanan `providers/M3U/ListM3u.js` yoluna yöneltilmiştir.
- Forklar upstream ilişkisini korur; bu manifest kaynak kodu kopyalamaz. Her scraper için upstream yazar ve lisans koşulları geçerlidir. Bazı kaynaklarda açık lisans dosyası bulunmamaktadır.
- İzlelan için Nuvio manifestini yayımlayan doğrulanmış bir GitHub deposu bulunamadı; bu nedenle özgün site URL’si kullanılır.
