# 3E Group Core — Denetim Zinciri Tanığı

Bu depo, 3E ürün ailesinin **denetim kayıtlarının bütünlük zincirini** dışarıya
yayımladığı yerdir.

Burada **hiçbir denetim kaydı, kişisel veri veya müşteri bilgisi yoktur.** Yalnızca
hash'ler ve sayılar bulunur. Bir hash, kapsadığı satırlar hakkında hiçbir şey açığa
çıkarmaz — bu yüzden yayımlanması güvenlidir, ve tam da bu yüzden işe yarar.

## Bu depo neye yarar

Platformun denetim tabloları yalnız eklenir (append-only) ve her dönemi bir **Merkle
kökü** ile mühürlenir. Bu zincir, *hiçbir kaydın sonradan değiştirilmediğini* gösterir.

Zincirin tek başına gösteremediği şey **ne zaman kurulduğudur** — prensipte tümü bugün
baştan üretilmiş olabilir. Bu deponun varlık sebebi budur: kökler buraya yayımlandıkça,
geçmiş bizim tarafımızdan yeniden yazılamaz hâle gelir.

## Tanıklığın dayandığı üç şart

| Şart | Neden |
|---|---|
| Depo **public** | Private depo yalnız GitHub'ın kendi kayıtlarına karşı tanıklık eder; üçüncü bir tarafa bağımsız olarak gösterilemez |
| `main` üzerinde **force-push ve silme kapalı** | Açık olsaydı geçmişi biz yeniden yazabilirdik ve mekanizma anlamını yitirirdi |
| Yazma yetkisi **yalnız bu depoya** | Dar yetkili bir deploy key kullanılır; süresi dolan bir jeton, tanığın **sessizce** yazılamaz hâle gelmesi demektir |

⚠ **Commit'in kendi tarihi kanıt değildir.** Commit tarihi yazan tarafın verdiği bir
alandır ve geriye alınabilir. Tanıklık değeri, **GitHub'ın push'u ne zaman aldığını kendi
tarafında kaydetmesinden** gelir; bu kayıt deponun public etkinlik geçmişinden okunur.
Bu yüzden mühür kaydında **zaman alanı yoktur**, yalnız commit referansı vardır.

## Dosya düzeni

```
roots/<ürün>/<zincir>.jsonl
```

Ürün başına ayrı klasör, çünkü tanık aile geneline hizmet eder: iki ürün aynı dosyaya
hiç dokunmaz ve bir ürünün yayını ötekini beklemez.

Her satır bir mühürdür (JSON):

| Alan | Anlamı |
|---|---|
| `chain` | Mührün kapsadığı zincir (`AUDIT` · `EVIDENCE`) |
| `from_seq` / `to_seq` | Mührün kapsadığı sıra numarası aralığı |
| `row_count` | Dönemdeki kayıt sayısı |
| `root_hash` | Dönem yapraklarının Merkle kökü (sha256, hex) |
| `previous_chain_hash` | Bir önceki mührün zincir hash'i (ilk mühürde `null`) |
| `chain_hash` | `sha256(previous_chain_hash ‖ root_hash)` |
| `leaf_rule` | Mührün üretildiği **kural adı** — bugün `sha256-canonical-v1` |

⛔ **`leaf_rule` yalnız hash fonksiyonunu değil, yaprağın nasıl yazıldığını da
adlandırır.** Kurallar zincirden kısa ömürlü olabilir; hangi halkanın hangi kural altında
üretildiği halkanın kendisinde yazılıdır. Tanımadığı bir kuralla mühürlenmiş halkayı
**sessizce geçen** bir doğrulama, tam da kuralın adının var olma sebebini ortadan kaldırır.

## Doğrulama

### 1. Zincirin kendi içinde tutarlılığı

Bu depo tek başına yeter; bize hiçbir şey sormaya gerek yok:

```bash
cat roots/core/audit.jsonl | python3 - <<'PY'
import hashlib, json, sys

previous = None
for line in sys.stdin:
    if not line.strip():
        continue
    seal = json.loads(line)

    if seal["leaf_rule"] != "sha256-canonical-v1":
        print("TANINMAYAN KURAL:", seal["leaf_rule"], "→ bu halka doğrulanamaz")
        continue

    if seal["previous_chain_hash"] != previous:
        print("ZINCIR KOPUK:", seal["from_seq"], "->", seal["to_seq"])

    expected = hashlib.sha256(
        ((seal["previous_chain_hash"] or "") + seal["root_hash"]).encode()
    ).hexdigest()

    if expected != seal["chain_hash"]:
        print("HALKA TUTMUYOR:", seal["from_seq"], "->", seal["to_seq"])

    previous = seal["chain_hash"]

print("bitti")
PY
```

### 2. Kökün yapraklardan yeniden üretilmesi

Yaprak (`leaf_hash`) ve kök kuralı — **uygulama kodu hiç kullanılmadan** yeniden
üretilebilir:

**Yaprak:** kanonik alanlar, bu sırayla, `0x1f` ile ayrılır; boş değer `0x00` ile temsil
edilir; içerikte geçen ayraç, boş işareti ve kaçış karakterinin kendisi `0x1b` ile
kaçırılır. Yaprak = `sha256(bu baytlar)`.

**Kök:** yapraklar sıra numarasına göre sıralanır, ikişer ikişer birleştirilip
`sha256(sol ‖ sağ)` alınır, tek kalan düğüm **kendisiyle** eşleştirilir (atılmaz —
atılsaydı iki farklı yaprak listesi aynı kökü üretebilirdi). Tek düğüm kalana kadar
tekrarlanır.

```bash
# Yaprakları veren taraf platformdur; kökü hesaplayan taraf sizsiniz.
python3 - leaves.txt <<'PY'
import hashlib, sys

leaves = [l.strip() for l in open(sys.argv[1]) if l.strip()]
level = leaves or [hashlib.sha256(b"").hexdigest()]

while len(level) > 1:
    level = [
        hashlib.sha256((level[i] + (level[i + 1] if i + 1 < len(level) else level[i])).encode()).hexdigest()
        for i in range(0, len(level), 2)
    ]

print(level[0])
PY
```

### 3. İlk satır — başlangıç işareti

⚠ `roots/core/audit.jsonl` dosyasının **ilk satırı** bir mühre karşılık gelmez:
`from_seq: 0 · to_seq: 0 · row_count: 0` ve kökü boş dizenin özetidir. 19.08.2026'da
yayın akışı doğrulanırken yazıldı ve tanık deposu silinemediği için yerinde bırakıldı —
kaydı düzeltmenin dürüst yolu, silmek değil **ne olduğunu yazmaktır**.

Doğrulama açısından zararsızdır: zincir bu satırdan başlar ve sonraki her halka ona
bağlanır. Yayın işi `previous_chain_hash`'i **tanığın kendi son halkasından** devam
ettirir, kendi veritabanımızdan değil; dışarıdan doğrulayan taraf yalnız bu dosyayı
gördüğü için bağlanması gereken halka da budur.

### 4. Yayım zamanının okunması

Mühür kaydında zaman **yoktur**. Bir kökün ne zaman yayımlandığını öğrenmek için deponun
public etkinlik geçmişine bakılır: ilgili commit'in push'unun GitHub tarafından
kaydedildiği an. Bu kayıt bizim yazamadığımız tek zamandır ve tanıklığın dayandığı şey
odur.
