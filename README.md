# Philosophers

42 Kocaeli müfredatı kapsamında, **C** dili, **POSIX threads (`pthreads`)** ve **mutex** senkronizasyonu kullanılarak çözülen klasik **Yemek Yiyen Filozoflar (Dining Philosophers)** eşzamanlılık problemi.

## Genel Bakış

Yuvarlak bir masa etrafında oturan N filozof ve her iki filozof arasında birer çatal bulunur. Her filozof sırasıyla **yemek yeme** (hem sol hem sağ çatalı tutarak), **uyuma** ve **düşünme** döngüsünü yürütür. Simülasyonun amacı kilitlenmeyi (deadlock) ve veri yarışlarını (data race) önlerken, herhangi bir filozofun açlıktan ölmesini milisaniye hassasiyetinde tespit etmektir.

## Eşzamanlılık (Concurrency) Tasarımı

- **Her Filozof İçin Bir Thread:** Her filozof kendi `pthread_t` iş parçacığı içinde çalışır (`launcher.c`).
- **Her Çatal İçin Bir Mutex:** Her çatal ayrı bir `pthread_mutex_t` kilidi ile korunur (`rules->forks[i]`).
- **Deadlock Önleme:** Çift numaralı filozoflar başlangıçta kısa bir gecikmeyle (`usleep`) devreye alınarak döngüsel bekleme (circular wait) kırılır.
- **Data Race Korumalı Durum İzleme:** Son yemek zamanı (`t_last_meal`), yemek sayacı (`x_ate`), tamamlanma durumu (`all_ate`), ölüm bayrağı (`dieded`) ve ekrana yazdırma işlemleri ayrı mutex'lerle (`t_last_meal_check`, `x_ate_check`, `dieded_check`, `all_ate_check`, `die_write` vb.) korunur.
- **Hassas Zamanlama ve Temiz Kapanış:** Özel `smart_sleep()` ve `death_checker()` fonksiyonları milisaniye aralıklarını izler; çıkışta tüm thread'ler `pthread_join()` ile beklenir, tüm mutex'ler ve ayrılan bellek alanları temizlenir.

## Proje Yapısı

```text
Philosophers/
├── Makefile       # ./philo dosyasını -Wall -Wextra -Werror -lpthread ile derler
├── philo.h        # Veri yapıları (t_philosopher, t_rules) ve fonksiyon prototipleri
├── main.c         # Argüman doğrulama ve simülasyon yaşam döngüsü
├── init.c         # Argüman ayrıştırma, filozof ve mutex başlatma
├── launcher.c     # Thread oluşturma, filozof döngüsü, ölüm izleyicisi ve temizlik
├── utils.c        # Yemek rutini, loglama, zaman damgası ve smart_sleep
└── utils2.c       # Yardımcı fonksiyonlar (ft_atoi, eat_control, bellek temizliği)
```

## Derleme ve Kullanım

### Gereksinimler

- POSIX threads (`-lpthread`) destekli `gcc`
- `make`

### Derleme

```bash
git clone https://github.com/mehmedemindalgic/Philosophers.git
cd Philosophers
make
```

### Çalıştırma

```bash
./philo <filozof_sayisi> <olme_suresi_ms> <yemek_suresi_ms> <uyku_suresi_ms> [zorunlu_yemek_sayisi]
```

| Argüman | Açıklama |
| :--- | :--- |
| `filozof_sayisi` | Masadaki filozof (ve çatal) sayısı |
| `olme_suresi_ms` | Bir filozofun yemek yemeden hayatta kalabileceği maksimum süre (ms) |
| `yemek_suresi_ms` | Bir filozofun iki çatalla yemek yeme süresi (ms) |
| `uyku_suresi_ms` | Bir filozofun uyuma süresi (ms) |
| `zorunlu_yemek_sayisi` *(opsiyonel)* | Tüm filozoflar en az bu sayı kadar yemek yediğinde simülasyon durur |

### Örnek Test Senaryoları

```bash
# Tek filozof — iki çatal alamayacağı için ~800ms sonra ölür
./philo 1 800 200 200

# 5 filozof — kimse ölmeden süresiz devam eder (durdurmak için Ctrl+C)
./philo 5 800 200 200

# 5 filozof — her biri 7 kez yemek yiyince temiz biçimde durur
./philo 5 800 200 200 7

# 4 filozof — sıkı zamanlama, kimse ölmemeli
./philo 4 410 200 200
```

### Temizlik

```bash
make clean    # Nesne dosyalarını siler
make fclean   # Nesne dosyalarını ve philo ikili dosyasını siler
make re       # Baştan temiz derleme yapar
```
