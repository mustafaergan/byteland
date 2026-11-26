# Byteland

"Byteland" algoritma sorusunun Java çözümü: ağaç biçiminde yollarla bağlı şehirlerin en az kaç adımda tek bir
devlette birleşebileceğini hesaplar. Graf yapısı ve eşleştirme mantığı elle yazılmıştır, JUnit testleri vardır.

> **Not:** Bu depo 2017 yılında örnek amaçlı yazıldı ve artık güncellenmiyor.

## Problem

- Başlangıçta her şehir bağımsız bir devlettir; birleşme adım adım ilerler.
- Diplomatik elçi sayısı sınırlı olduğu için bir devlet her adımda en fazla bir başka devletle birleşmeye
  katılabilir. İki devlet ancak aralarında doğrudan yol bulunan iki şehirleri varsa birleşebilir.
- Bütün şehirler tek bir devlete ait olduğunda birleşme tamamlanır.
- Amaç, birleşmeyi olabildiğince az adımda bitirecek bir görüşme takvimi kurmaktır.

**Girdi:** İlk satırda test sayısı `t` (1000'den az). Her test iki satırdır: önce şehir sayısı `k`
(2 ≤ k ≤ 600, şehirler 0..k-1 numaralı), sonra tam olarak `k-1` sayı. `i`. sayının değeri `p` ise `i+1` ile `p`
numaralı şehirler arasında yol vardır.

**Çıktı:** Her test için birleşmenin en az kaç adımda tamamlanacağını gösteren tek bir sayı.

Örnek girdi:

```
3
4
0 1 2
8
0 1 2 0 0 3 3
9
0 1 1 1 1 0 2 2
```

Beklenen çıktı:

```
2
4
5
```

## İçerik

| Yol | Ne yapar |
|---|---|
| `src/main/java/.../App.java` | Girdiyi konsoldan okur, her test için sonucu yazdırır |
| `src/main/java/.../graph/` | `Graph`, `Vertex`, `Edge` sınıfları |
| `src/main/java/.../matching/EdmondsMaximumMatching.java` | Adım sayısını hesaplayan sınıf |
| `src/test/java/...` | JUnit testleri (`ByteLandSuitTest` hepsini birlikte çalıştırır) |

## Teknolojiler

- Java, Maven
- JUnit 4.13.2 (yalnızca testler için)

## Çalıştırma

Proje bir Maven projesidir; Eclipse, NetBeans ya da IntelliJ IDEA'ya içe aktarılabilir.
`com.mustafaergan.byteland.App` sınıfını çalıştırıp yukarıdaki örnek girdiyi konsola yazın. Program her satırı
ayrı okuduğu için girdide boş satır bırakmayın.

Testleri komut satırından çalıştırmak için:

```bash
mvn test
```

`pom.xml` içinde Java sürümü belirtilmediğinden yeni JDK'larda derleme hata verirse sürümü komutta verin:
`mvn test -Dmaven.compiler.source=8 -Dmaven.compiler.target=8`.
