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

> **Not:** ManifestWork üretimi şu an **devre dışıdır**. İlgili kod ileride
> kullanılmak üzere scriptte tutulmaktadır; ayrıntılar için
> [ManifestWork üretimi (devre dışı)](#manifestwork-üretimi-devre-dışı)
> bölümüne bakın.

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

Seçim yalnızca `resources/<policy>/overlays/` altındaki dizinlere göre yapılır.
`resources/<policy>/change/` dizinleri dikkate alınmaz.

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

### Eski label formatından geçiş

Önceki sürümler `sot/<policy>=<değer>` formatında label üretiyordu. Yeni script
bu label'ları silmez; `sot/day2-<policy>` label'ları bunların yanına eklenir.
Placement'lar yeni label'lara geçirildikten sonra eski label'lar hub üzerinde
şu şekilde kaldırılabilir:

```bash
oc label managedcluster <cluster> sot/<policy>-
```

## ManifestWork üretimi (devre dışı)

> Bu özellik şu an **kapalıdır**; script ManifestWork veya
> `apply-manifestworks-<cluster>.sh` üretmez. Kod ileride kullanılmak üzere
> scriptte tutulmaktadır. Tekrar açmak için scriptte:
>
> 1. `GENERATE_MANIFESTWORK=true` yapın.
> 2. `main` içindeki `prepare_manifestwork_tools` ve `generate_manifestworks`
>    çağrılarını, `write_output` içindeki ManifestWork bloklarını,
>    `prepare_output_dir` içindeki alt dizin kontrolünü ve `parse_args`
>    içindeki `--no-manifestwork` seçeneğini yorumdan çıkarın
>    (`[DEVRE DIŞI]` ile işaretlidir).
>
> Açıldığında [`yq`](https://github.com/mikefarah/yq) **v4+** (mikefarah) ve
> `kubectl`, `oc` veya `kustomize` araçlarından biri gerekir. `change/`
> desteği kaldırıldığı için yalnızca `overlays-<x>` seçimleri derlenir.
>
> Aşağıdaki bölümler özellik açıldığındaki davranışı referans olarak
> anlatmaktadır.

Açıkken üretilen ek çıktılar:

| Çıktı | İçerik |
|---|---|
| `apply-manifestworks-<cluster>.sh` | `manifestwork/` altındaki ManifestWork'leri tek seferlik uygulayan script: oluştur → `Applied` bekle → sil |
| `manifestwork/manifestwork-<cluster>-<policy>-<secim>.yaml` | Seçilen her overlay dizininin `kubectl kustomize` çıktısını içeren, `propagationPolicy: Orphan` ve `updateStrategy: ServerSideApply` (`force`) ayarlı OCM ManifestWork |

`manifestwork/` dizini birden fazla çalıştırmanın dosyalarını biriktirebilir.
Script eski dosyaları silmez. Aynı cluster için önceki bir çalıştırmadan kalan
ve bu çalıştırmada üretilmeyen dosyalar için uyarı verir. Uygulama scripti
yalnızca o çalıştırmada üretilen ManifestWork'leri uygular.

ManifestWork'ler, cluster kurulumunda yalnızca bir kez uygulanması gereken
kritik altyapı yapılandırmalarını (KubeletConfig, MachineConfigPool vb.)
hedef cluster'a doğrudan enjekte etmek için kullanılır. Bu kaynaklar sürekli
bir ACM Policy yaşam döngüsüne bağlanmaz.

Seçim sonucu ile derlenen dizin arasındaki eşleşme:

| Seçim (label değeri) | Derlenen dizin |
|---|---|
| `overlays-<x>` | `resources/<policy>/overlays/<x>/` |
| `base` | ManifestWork üretilmez (ACM Policy tarafından yönetilir) |

Her seçim için ayrı bir ManifestWork üretilir:

```yaml
apiVersion: work.open-cluster-management.io/v1
kind: ManifestWork
metadata:
  name: <cluster>-<policy>-<secim>
  namespace: <cluster>          # hub'daki managed cluster namespace'i
  labels:
    app.kubernetes.io/managed-by: acm-day2-label-generator
    acm-sot/policy: <policy>
    acm-sot/selection: <secim>
  annotations:
    acm-sot/source-path: <policy>/overlays/<x>
    acm-sot/lifecycle: apply-once
spec:
  deleteOption:
    propagationPolicy: Orphan   # ManifestWork silinse de objeler cluster'da kalır
  manifestConfigs:              # her manifest için bir girdi
    - resourceIdentifier:
        group: machineconfiguration.openshift.io
        resource: kubeletconfigs
        name: set-max-pods
        # namespace: yalnızca namespaced objelerde
      updateStrategy:
        type: ServerSideApply   # yoksa oluştur, varsa güncelle
        serverSideApply:
          force: true           # başka field manager'lara ait alanları devral
  workload:
    manifests:
      - <kubectl kustomize çıktısındaki her obje>
```

### Tek seferlik uygulama: uygula → bekle → sil

OCM'de "bir kez uygula, sonra bırak" diye bir `updateStrategy` yoktur.
`ServerSideApply`, ManifestWork hub'da durduğu sürece objeyi yönetmeye ve
drift'i geri almaya devam eder. Bu yüzden tek seferlik davranış, ManifestWork
uygulandıktan sonra silinerek elde edilir:

| Ayar / adım | Etkisi |
|---|---|
| `updateStrategy: ServerSideApply` + `force: true` | Obje yoksa oluşturulur; varsa yalnızca manifestteki alanlar güncellenir. Installer veya operator'ün sahiplendiği alanlar da devralınır. |
| `deleteOption.propagationPolicy: Orphan` | ManifestWork silindiğinde objeler cluster'dan silinmez. |
| `apply-manifestworks-<cluster>.sh` | Her ManifestWork'ü oluşturur, `Applied` koşulunu bekler ve siler. Silme sonrası objeler cluster'da kalır ve artık hiçbir şey tarafından yönetilmez. |

Hub üzerinde uygulamak için (label scriptinden sonra):

```bash
bash apply-manifestworks-ocp-prod-01.sh
```

`apply-manifestworks-<cluster>.sh`, ManifestWork dosyalarını kendi bulunduğu
dizindeki `manifestwork/` alt dizininden okur; bu yüzden hangi dizinden
çalıştırıldığı fark etmez. Her ManifestWork için sırasıyla şunları yapar:

1. Önceki bir çalıştırmadan kalan aynı adlı ManifestWork'ü siler. Bunun nedeni,
   eski `Applied` durumunun yanlış pozitif vermesini önlemek. `Orphan` olduğu
   için objeler etkilenmez.
2. ManifestWork'ü `oc create` ile oluşturur.
3. `oc wait --for=condition=Applied` ile uygulanmasını bekler.
4. ManifestWork'ü siler.

Bekleme zaman aşımına uğrarsa script hata koduyla durur. Bu durumda
ManifestWork'ün koşullarını ekrana basar, sonraki ManifestWork'lere geçmez ve
hatalı ManifestWork'ü incelenmek üzere hub'da bırakır.

| Ortam değişkeni | Varsayılan | Açıklama |
|---|---|---|
| `OC` | `oc` | Kullanılacak CLI (`kubectl` de olabilir) |
| `MANIFESTWORK_TIMEOUT` | `10m` | Silme ve `Applied` bekleme adımlarının her biri için zaman aşımı |

Dikkat edilmesi gerekenler:

- ManifestWork dosyalarını doğrudan `oc apply` ile uygulamayın. Bu durumda
  silinene kadar objeleri `ServerSideApply` ile yönetmeye ve drift'i geri almaya
  devam ederler.
- Var olan bir `KubeletConfig`, `MachineConfig` veya `ContainerRuntimeConfig`
  güncellenirse MCO ilgili pool'daki node'ları sırayla yeniden başlatır. Script
  `machineconfiguration.openshift.io` objeleri için uyarı verir. Bu tür
  değişiklikleri bakım penceresinde uygulayın.
- `resourceIdentifier.resource`, Kind'ın çoğul resource adıdır ve standart çoğul
  kuralıyla türetilir (`KubeletConfig` → `kubeletconfigs`, `Proxy` → `proxies`).
  Kurala uymayan bir Kind için yanlış ad üretilirse `ServerSideApply` o objeye
  uygulanmaz. Obje yine uygulanır, ama varsayılan `Update` stratejisiyle (tüm
  objeyi yazarak) ve sessizce. Böyle Kind'ları scriptteki
  `KIND_RESOURCE_OVERRIDES` dizisine `Kind=resource` olarak ekleyin. Doğru adı
  `oc api-resources | grep -i <kind>` ile kontrol edebilirsiniz. Script her
  ManifestWork için kullanılan `resource/name` listesini ekrana basar.
- `updateStrategy` alanı eski ACM/OCM sürümlerinde bulunmaz. Hub'ınızda
  desteklendiğini şu komutla doğrulayın:
  `oc explain manifestwork.spec.manifestConfigs.updateStrategy.serverSideApply`

### Doğrulamalar ve hata yönetimi

- Seçilen her dizin ve içindeki `kustomization.yaml` (veya `.yml` /
  `Kustomization`), derlemeye başlamadan önce kontrol edilir. Biri eksikse
  script sonlanır.
- Kustomize derlemesi başarısız olursa kustomize hata çıktısı gösterilir ve
  script sonlanır.
- Derleme boş çıkarsa veya `apiVersion`/`kind` içermeyen bir doküman varsa
  script sonlanır.
- Üretilen dosya tekrar okunarak şunlar doğrulanır: `propagationPolicy: Orphan`
  değeri, manifest sayısı ve her manifest için bir `ServerSideApply` (`force`)
  girdisi olduğu.
- Tüm çıktılar önce geçici bir dizinde hazırlanır ve yalnızca tüm adımlar
  başarılıysa çıktı dizinine taşınır. Hata durumunda yarım çıktı kalmaz.
- Uyarılar:
  - `Secret` içeren çıktılar için: dosyayı git'e commit etmeyin.
  - Managed cluster'a gönderilecek ACM hub objeleri (`Policy`,
    `PlacementBinding` vb.) için.
  - OCM'in 500 KiB manifest sınırını aşan dosyalar için.
  - Güncellendiğinde node yeniden başlatmasına yol açabilecek
    `machineconfiguration.openshift.io` objeleri için.
