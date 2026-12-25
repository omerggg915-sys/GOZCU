# Üçüncü taraf lisansları

GÖZCÜ, aşağıdaki açık kaynak kütüphanelerini içerir. Her lisans ve ilgili bildirimler licenses klasöründe bulunur.

| Kütüphane | Sürüm | Lisans |
| --- | ---: | --- |
| LibreHardwareMonitorLib | 0.9.6 | MPL-2.0; proje üçüncü taraf bildirimleri de eklendi |
| DiskInfoToolkit | 1.1.2 | MPL-2.0 |
| RAMSPDToolkit-NDD | 1.4.2 | MPL-2.0 |
| BlackSharp.Core | 1.0.7 | MPL-2.0 |
| HidSharp | 2.6.4 | Apache-2.0 |
| System.Management | 10.0.2 | MIT |
| System.Memory | 4.6.3 | MIT |
| System.Threading.AccessControl | 10.0.3 | MIT |
| System.CodeDom | 10.0.2 | MIT |
| System.Buffers | 4.6.1 | MIT |
| System.Numerics.Vectors | 4.6.1 | MIT |
| System.Runtime.CompilerServices.Unsafe | 6.1.2 | MIT |
| System.Security.AccessControl | 6.0.0 | MIT |
| System.Security.Principal.Windows | 5.0.0 | MIT |
| PresentMon console (Intel) | 2.6.0 | MIT; upstream lisansı `licenses/PresentMon-LICENSE.txt` içinde |
| llama.cpp CPU sunucusu | b12551 | MIT; `licenses/llama.cpp/LICENSE.txt` içinde; OpenMP bileşeni için LLVM istisnası `tools/llama-cpu/LICENSE-LLVM-OpenMP.txt` içinde |
| Qwen3.5 GGUF modelleri (isteğe bağlı indirilir) | 0.8B Q4_0 / 2B Q4_K_M | Apache-2.0; ağırlıklar pakete eklenmez, [ggml-org 0.8B](https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF) ve [bartowski 2B GGUF](https://huggingface.co/bartowski/Qwen_Qwen3.5-2B-GGUF) kaynaklarından kullanıcı isteğiyle indirilir |
| Etkin RAM CL çözücüsü (CPU ZeeZ temiz oda projesinden uyarlama) | 2026 | MIT; bildirim `licenses/CPU-ZeeZ-LICENSE-MIT.txt` içinde |
| NVIDIA NVAPI Pstates20 interop düzeni ve referans kodu | 2026 | MIT; bildirim `licenses/Simple-Nvidia-Undervolt-MIT.txt` içinde; GÖZCÜ kendi minimal interop katmanını kullanır |
| PawnIO bellek modülleri (`IntelMCHBAR.bin`, `AMDFamily17.bin`) | 0.2.11 | LGPL-2.1-or-later; `drivers/pawnio-modules/COPYING` ve kaynak kodu pakette |
| Inter Variable font | variable | SIL Open Font License 1.1; tam metin `assets/fonts/Inter-OFL.txt` içinde |
| Microsoft Edge WebView2 SDK | 1.0.4370.26 | BSD-3-Clause; `licenses/Microsoft-WebView2-LICENSE.txt` ve `licenses/Microsoft-WebView2-NOTICE.txt` içinde |

PresentMon dağıtımı resmi Intel GameTechDev GitHub sürümünden alınmıştır. İndirilen EXE'nin Authenticode imzası Intel Corporation olarak doğrulandı.

SHA-256: `B2A706BC6AD475749E3B7E3409263AA1E6906D45BDCF993F6DBC0F660188F1AF`

## PawnIO kurucusu

`drivers/PawnIO_setup.exe` dosyası LibreHardwareMonitor v0.9.6 ile uyumlu, namazso.eu tarafından imzalanmış resmi PawnIO kurucusudur (2.2.0.0). Kurulum dosyası değiştirilmeden dağıtılır ve GÖZCÜ kurulurken Windows yönetici onayından sonra sessiz kurulum kipinde çalıştırılır. PawnIO sürücüsü GPL-2.0-or-later ve aygıtın IOCTL arayüzünü kullanan bağımsız modüller için telif sahibinin özel istisnası kapsamındadır. Kaynak: https://github.com/namazso/PawnIO.Setup/releases/tag/2.2.0

SHA-256: `1f519a22e47187f70a1379a48ca604981c4fcf694f4e65b734aaa74a9fba3032`

## Etkin RAM CL okuması

Etkin CL çözücüsü CPU ZeeZ projesindeki temiz oda register çözümünden
uyarlanmıştır. Kaynak: https://github.com/joaoregis/cpuzeez — MIT lisansı ve
orijinal telif bildirimi `licenses/CPU-ZeeZ-LICENSE-MIT.txt` içindedir.
CPU-Z/CPUID kodu, tablosu veya SDK'sı kullanılmamıştır.

Etkin bellek zamanlamalarını okumak için PawnIO.Modules 0.2.11 sürümündeki
`IntelMCHBAR.bin` ve `AMDFamily17.bin` kullanılır. İki modül resmi sürüm
paketinden değiştirilmeden alınmıştır; resmi paket SHA-256 değeri:
`43608cb89bc84247fef1368a139013f7d043e17db6d6c8dfc9b46bf0905a81f4`.
LGPL-2.1-or-later lisansının tam metni, kaynak dosyaları ve sürüm bilgisi
`drivers/pawnio-modules/` altındadır. Modüller GÖZCÜ'ye statik olarak
bağlanmaz; uygulama bunları ayrı dosyalar olarak PawnIO'ya yükler.

GÖZCÜ yalnızca bellek denetleyicisinin etkin CL kayıtlarını okur. Windows
yönetici izni, PawnIO ve desteklenen Intel/AMD işlemci nesli gerekir. CL
değeri SPD/XMP profilinden tahmin edilmez. Desteklenmeyen veya okunamayan
sistemlerde uygulama açık durum mesajı gösterir.

## Marka logoları

Üretici simgelerinin kaynakları, Simple Icons paket sürümü, lisans notları ve JMicron/BORY görsellerinin atıfları `assets/brands/NOTICE.txt` içinde listelenmiştir. Logolar şeffaf arka planlı dosyalardır. Her marka sahibinin tescilli işaret hakları kendisine aittir.
