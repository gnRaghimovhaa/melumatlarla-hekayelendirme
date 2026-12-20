# Data Story - Internship Applications Analysis

## Auditoriya

Bu analiz internship proqramının menecerləri və qərar verən şəxslər üçün hazırlanmışdır.

## Qərar ehtiyacı

Məqsəd müraciətlərin vəziyyətini, iştirakçı maraqlarını və zaman üzrə dəyişiklikləri analiz edərək proqram prosesinin yaxşılaşdırılması üçün qərar dəstəyi verməkdir.

---



## Əsas biznes sualı

Müraciətlərin nəticələri və proqram seçimləri hansı tendensiyaları göstərir və internship prosesini yaxşılaşdırmaq üçün hansı imkanlar mövcuddur?


--- 


## Əsas tapıntılar

### Tapıntı 1

Müraciətlərin 34%-i qəbul olunub, 36%-i rədd edilib, 30%-i isə hələ gözləmə mərhələsindədir.

**Sübut:** status_distribution.png

---

### Tapıntı 2

Ən çox müraciət AI Automation proqramına (27), ən az isə Backend proqramına (23) edilib. Proqramlar arasında böyük fərq yoxdur.

**Sübut:** program_distribution.png

---

### Tapıntı 3

Müraciətlərin sayı bütün həftələrdə eyni olmayıb. Bəzi həftələrdə artım, bəzi həftələrdə isə azalma görünür.

**Sübut:** applications_over_time.png


--- 


## Problem

İnternship proqramına edilən müraciətlərin nəticələrini başa düşmək və əsas göstəriciləri aydın şəkildə təqdim etmək lazımdır.

## Məqsəd

Bu analizin məqsədi müraciətlərin vəziyyətini, proqramlar üzrə paylanmasını və zaman üzrə dəyişməsini göstərməkdir. Əldə olunan nəticələr qərar vermə prosesinə kömək etmək üçün hazırlanıb.


---


## Tövsiyə

- Gözləmədə olan müraciətlər daha tez qiymətləndirilə bilər.
- Daha az müraciət alan proqramlar üçün əlavə tanıtım aparıla bilər.
- Müraciətlərin azaldığı həftələr izlənilərək səbəbləri araşdırıla bilər.


---


## Məhdudiyyətlər

- Analiz sintetik məlumat üzərində aparılıb.
- Bu nəticələr real statistik məlumatı əks etdirmir.
- Qrafiklər yalnız mövcud məlumat əsasında hazırlanıb.


## Əsas sual

**Sual:** Müraciətlər hansı həftədə azalır?

Bu suala cavab vermək üçün "applications_over_time.png" və "status_distribution.png" qrafiklərindən istifadə olunub.

### Fakt 1

Müraciətlərin sayı bütün həftələrdə eyni deyil.

### Fakt 2

Bəzi həftələrdə əvvəlki həftə ilə müqayisədə müraciət sayı azalır.

### Fakt 3

Müraciətlərin bir hissəsi hələ də PENDING statusundadır. Bu səbəbdən yekun nəticələr gələcəkdə dəyişə bilər.

### Tövsiyə

Müraciətlərin azaldığı həftələr ayrıca izlənilməli və bunun səbəbi əlavə məlumatlarla araşdırılmalıdır.


