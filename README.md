# Kali Siber Lab

Tarayıcıda çalışan, **tamamen simüle edilmiş**, Kali-style siber güvenlik eğitim laboratuvarı.
Kurulum gerektirmez: bağlantıyı açın ve kullanmaya başlayın.

### ▶ [Uygulamayı aç](https://yigithanenez.github.io/Kali_Siber_Lab/)

![Kali Siber Lab terminali](docs/terminal.png)

## Neler var?

| Bölüm                    | İçerik                                                                      |
| ------------------------ | --------------------------------------------------------------------------- |
| **El Kitabı**            | 20 bölüm, çalıştırılabilir örnekler, sorular ve başvuru kartı               |
| **Kali Masaüstü**        | Dosya yöneticisi, Firefox, Wireshark, Zenmap ve Johnny gibi 18 uygulama     |
| **Kali Terminali**       | 183 komut; boru, yönlendirme, değişken ve betik desteği                     |
| **Komut Sıralama**       | Karışık komutları doğru sıraya dizme alıştırmaları                          |
| **Çözümlü Alıştırmalar** | İpuçlu ve adım adım çözümlü 199 alıştırma                                   |
| **Görevler**             | Keşiften rapora, kurgusal bir ağ üzerinde çözülen 68 görev                  |
| **Siber Asistan**        | Bağlama duyarlı çevrimdışı mentor: adım ipuçları, hata teşhisi ve komut anatomisi |

| Masaüstü                          | El Kitabı                           | Görevler                          |
| --------------------------------- | ----------------------------------- | --------------------------------- |
| ![Kali Masaüstü](docs/masaustu.png) | ![El Kitabı](docs/el-kitabi.png) | ![Görevler](docs/gorevler.png) |

## Nasıl kullanılır?

**Çevrimiçi:** [yigithanenez.github.io/Kali_Siber_Lab](https://yigithanenez.github.io/Kali_Siber_Lab/)
adresini açın.

**İnternetsiz:** [`index.html`](index.html) dosyasını indirip çift tıklayın. Kod, yazı tipleri ve
verilerin tamamı bu tek dosyanın içindedir.

İlk adım için **Kali Terminali** sayfasında `help` yazın ya da **Görevler** sayfasından bir görev
başlatın. İlerlemeniz yalnızca kendi tarayıcınızda saklanır.

## Simülasyon ve güvenlik

- Gerçek ağ isteği, port taraması veya saldırı yapılmaz; makineler, IP adresleri ve kullanıcılar kurgusaldır.
- Yazılan komutlar bilgisayarınızda çalışmaz; tarayıcı içindeki simüle kabuk tarafından yorumlanır.
- Sayfanın güvenlik ilkesi (`connect-src 'none'`) uygulamanın ağ bağlantısı kurmasını engeller.

> **Etik not:** Burada öğrenilen teknikler yalnızca sahibinden yazılı izin alınmış sistemlerde
> kullanılabilir. İzinsiz kullanım suçtur.

## Teknoloji

TypeScript, React, xterm.js ve Vite ile geliştirildi. Bu depo uygulamanın derlenmiş, yayına hazır
sürümünü içerir.

## Lisans ve teşekkür

[MIT](LICENSE) © 2026 Yiğithan Enez. Yazı tipleri ve kütüphaneler kendi lisanslarına tabidir:
[THIRD_PARTY.md](THIRD_PARTY.md).

El kitabı konuları ve sıralama alıştırması fikirleri, hocamın ders materyalinden uyarlanmıştır;
metinler ve komutlar yeniden yazılmıştır.

Bu bağımsız bir eğitim projesidir; Kali Linux veya Offensive Security ile bağı yoktur ve onlar
tarafından onaylanmamıştır.
