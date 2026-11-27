# STM32F103RB Potansiyometre Kontrollü PWM LED Parlaklık Kontrolü

Bu projede **STM32F103RBT6 (Nucleo-F103RB)** mikrodenetleyicisi kullanılarak harici bir potansiyometreden okunan analog gerilim değerine göre **PWM (Pulse Width Modulation)** sinyali üretilmesi ve bu sinyal ile bir LED'in parlaklığının kademeli olarak ayarlanması amaçlanmıştır.

---

## Sistem Amacı ve Çalışma Prensibi

1. **Analog Değer Okuma (ADC):** $10\text{ k}\Omega$ potansiyometrenin orta ucundan (wiper) alınan $0\text{ V} - 3.3\text{ V}$ aralığındaki analog gerilim, `PA1` (`ADC1_IN1`) pini üzerinden 12-bit çözünürlükle ($0 - 4095$) dijital veriye dönüştürülür.
2. **PWM Sinyali Üretimi (TIM2):** Okunan dijital değer, `TIM2_CH1` (`PA0`) pini üzerinden üretilen PWM sinyalinin görev döngüsüne (*Duty Cycle*) oranlanır ve $330\ \Omega$ akım sınırlama direnci üzerinden bağlı olan yeşil LED'in parlaklığı kontrol edilir.

---

## Donanım ve Pin Bağlantıları

| Pin | Görev | Bağlı Bileşen |
| :--- | :--- | :--- |
| **PA1 (`ADC1_IN1`)** | Analog Giriş (12-bit ADC) | $10\text{ k}\Omega$ Potansiyometre Orta Ucu |
| **PA0 (`TIM2_CH1`)** | PWM Çıkışı (1 kHz) | $330\ \Omega$ Direnç + Yeşil LED |
| **3.3V / GND** | Besleme ve Referans | Potansiyometre Sabit Uçları & LED Katodu |
| **PA13 / PA14** | SWDIO / SWCLK | Dahili ST-LINK V2-1 Programlayıcı |

---

## Matematiksel Ölçekleme

12-bit ADC birimi ($0 - 4095$) ile okunan ham değer ($D_{\text{ADC}}$), zamanlayıcının periyot değerine (`ARR = 999`) oranlanarak karşılaştırma kaydedicisine (`CCR1`) aktarılır:

$$\text{CCR1} = \frac{D_{\text{ADC}} \times 999}{4095}$$

* **Potansiyometre en düşük konumdayken ($0\text{ V}$):** $D_{\text{ADC}} = 0 \implies \%0\text{ Duty Cycle}$ (LED sönük)
* **Potansiyometre en yüksek konumdayken ($3.3\text{ V}$):** $D_{\text{ADC}} = 4095 \implies \%100\text{ Duty Cycle}$ (LED tam parlak)

---

## Karşılaşılan Sorun: ST-LINK Bağlantı Kopması (`Target is not responding`)

Proteus simülasyon ortamında doğrulanan devre fiziksel breadboard üzerine kurulup STM32CubeIDE üzerinden test edildiğinde; bilgisayar kartı tanımış ve **Debug** oturumunu başlatmış, ancak değişkenleri **Live Expressions** üzerinden izlemek amacıyla kod çalıştırıldığında (**Resume / F8**) kart ile bağlantı koparak aşağıdaki hata alınmıştır:

```text
Target is not responding, retrying...
Target is not responding, retrying...
GdbSession: Lost target connection. Exiting...
