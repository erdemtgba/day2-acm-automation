# ACM Day-2 Label Generator

`acm-day2-label-generator.sh`, `policy-repo` içindeki policy overlay ve base
dizinlerini analiz eder ve Hub cluster üzerinde çalıştırılacak managed cluster
label scriptini üretir:

| Çıktı | İçerik |
|---|---|
| `apply-labels-<cluster>.sh` | `oc label managedcluster` komutları (çalıştırılabilir script) |

Üretilen label'lar şu standarttadır:

```
sot/day2-<policy>=overlays-<overlay>   # policy'nin overlay'i varsa
sot/day2-<policy>=base                 # policy'nin overlay'i yoksa
```

Örnek:

```bash
oc label managedcluster ocp-prod-01 sot/day2-logging6=overlays-prod --overwrite
oc label managedcluster ocp-prod-01 sot/day2-kubeletmaster=base --overwrite
```

## Gereksinimler

- `bash` 3.2+ ve `git` (remote repo için)
- Opsiyonel: `whiptail` veya `dialog`. Bunlar yoksa standart `read` akışı kullanılır.

## Kullanım

```bash
chmod +x acm-day2-label-generator.sh
./acm-day2-label-generator.sh --repo /path/to/policy-repo --cluster ocp-prod-01
```

| Seçenek | Ortam değişkeni | Açıklama |
|---|---|---|
| `--repo VALUE` | `POLICY_REPO` | Yerel policy-repo yolu veya Git remote URL'si |
| `--cluster NAME` | `CLUSTER_NAME` | Managed cluster adı; verilmezse sorulur |
| `--output-dir DIR` | | Çıktı dizini (varsayılan: `.`); yoksa oluşturulur |
| `--output PATH` | | Label scriptinin yolu (varsayılan: `DIR/apply-labels-<cluster>.sh`) |

`--repo` bir yerel checkout yolu veya Git remote URL'si olabilir. Remote repo
geçici bir dizine shallow clone edilir ve işlem bitince temizlenir:

```bash
./acm-day2-label-generator.sh \
	--repo https://github.com/example/policy-repo.git \
	--cluster ocp-prod-01 \
	--output-dir out/
```

Repo hiç verilmezse lokal testler için örnek policy ağacını temsil eden mock
envanter kullanılır. Verilen yerel repo veya remote URL geçersizse script hata
ile sonlanır. Script, checkout içindeki `resources` dizinini bulur ve yalnızca
bu dizinin altındaki policy'leri kullanır. Repo kökünde `resources` yoksa alt
dizinlerdeki `resources` dizinlerini de bulur.

Cluster adı, hub'da aynı adlı namespace'e karşılık geldiği için DNS-1123 label
kuralına uymalıdır: küçük harf, rakam ve `-`, en fazla 63 karakter.

Label adının `sot/` sonrasındaki kısmı (`day2-<policy>`) ve label değeri
Kubernetes kuralı gereği en fazla 63 karakter olabilir; aşan veya geçersiz
karakter içeren değerlerde script hata verir.

Hub üzerinde uygulamak için:

```bash
bash apply-labels-ocp-prod-01.sh
```

## Overlay seçimleri

Seçim `resources/<policy>/overlays/` altındaki dizinlere göre yapılır.

- **Birden fazla overlay:** Kullanıcıya menüyle sorulur ve
  `sot/day2-<policy>=overlays-<overlay>` üretilir.
- **Tek overlay:** Sorulmadan o overlay seçilir.
- **Overlay yok:** Kullanıcıya hiçbir şey sorulmadan
  `sot/day2-<policy>=base` üretilir.

Script tüm policy'leri taradıktan sonra aynı overlay kümesine sahip policy'leri
gruplar. Örneğin `prod,test` kullanan policy'ler birlikte gösterilir;
`prod,test,staging` kullanan policy'ler ise ayrı bir grup olarak ele alınır.
Grup seçiminde seçilen overlay, gruptaki tüm policy'lere uygulanır.
Aynı overlay kümesine sahip olmayan policy'ler ayrı ayrı sorulur.
