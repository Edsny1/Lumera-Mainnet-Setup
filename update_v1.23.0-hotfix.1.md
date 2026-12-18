# Lumera Mainnet Upgrade: v1.23.0 → v1.23.0-hotfix.1

| | |
|---|---|
| Proposal | #18 (Software Upgrade) |
| Plan adı | `v1.23.0-hotfix.1` |
| Upgrade yüksekliği | `8414000` |
| Tahmini zaman | 22 Aralık 2026, ~16:10 UTC (~19:10 TSİ) |
| Oylama bitişi | yükseklikten yaklaşık 12 saat önce (~07:10 TSİ). Şimdi oy ver, bekleme |
| Binary | `lumera_v1.23.0-hotfix.1_linux_amd64.tar.gz` |
| SHA256 | `a3d9296e9e8483109d44af36a701bd8b3f6b8c16a59ebeff059ec68cd77d2629` |
| libwasmvm | v3.0.8 (v1.23.0 ile aynı sürüm) |

Bu rehber cosmovisor + izole libwasmvm kurulumu içindir (`~/.lumera/lib/<tag>` ve RPATH). Mainnet'te operatör anahtarı EVM migrasyonundan sonra **`wallet-evm`** olduğu için oy bununla verilir.

---

## ⛔ Önce bunları oku

1. Yükseklik gelene kadar node **v1.23.0** ile çalışmaya devam eder. `current` symlink'ini yeni binary'e çevirme ve yeni binary'i başlatma. Aksi halde node `BINARY UPDATED BEFORE TRIGGER` hatasıyla durur.
2. Arşivdeki **`install.sh`'ı çalıştırma**. Bu script `lumerad`'ı `/usr/local/bin`'e kopyalar. Orada `current/bin/lumerad`'a giden bir symlink varsa kopyalama symlink'in içinden geçip çalışan v1.23.0 binary'sinin üzerine yazar. Cosmovisor kullanıyorsan gerekli değil.
3. Arşivi kendi klasöründe aç (`~/hotfix`). Yanlışlıkla `~/bin` içindeki eski dosyalarla karışmasın.
4. Eski `wallet` adresi (`lumera1q498...`) zincirde artık yok. İşlemleri `wallet-evm` ile yap.

---

## 1) Oy ver (proposal #18)

```bash
lumerad tx gov vote 18 yes --from wallet-evm --keyring-backend file --chain-id lumera-mainnet-1 --node http://localhost:21657 --gas auto --gas-adjustment 1.5 --gas-prices 0.025ulume -y
```

Oyun kaydedildi mi kontrol et:

```bash
lumerad q gov vote 18 $(lumerad keys show wallet-evm -a --keyring-backend file) --node http://localhost:21657
```

**Beklenen:** `option: VOTE_OPTION_YES` (veya `options` içinde `VOTE_OPTION_YES`).

---

## 2) Binary'yi hazırla (yükseklikten ÖNCE)

### Yöntem A: Kurulum script'iyle (önerilen)

Ana menü → **11) Güncelleme (Upgrade)** → **1) Yeni güncelleme hazırla**

| Soru | Cevap |
|---|---|
| Upgrade adı / versiyon | `v1.23.0-hotfix.1` |
| Upgrade blok yüksekliği | `8414000` |
| GitHub release tag | Enter (varsayılan: `v1.23.0-hotfix.1`) |
| Arşiv SHA256 | `a3d9296e9e8483109d44af36a701bd8b3f6b8c16a59ebeff059ec68cd77d2629` |

Script indirir, checksum'ı doğrular, libwasmvm'i `~/.lumera/lib/v1.23.0-hotfix.1/` altına koyar, RPATH'i ayarlar ve yükseklikte geçişi izleyen watcher'ı başlatır. Plan zincirde henüz yoksa (oylama bitmediyse) adı ve yüksekliği senin girmen gerekir.

### Yöntem B: Elle

```bash
sudo apt-get install -y patchelf wget
```

```bash
mkdir -p $HOME/hotfix && cd $HOME/hotfix
```

```bash
wget https://github.com/LumeraProtocol/lumera/releases/download/v1.23.0-hotfix.1/lumera_v1.23.0-hotfix.1_linux_amd64.tar.gz
```

```bash
echo "a3d9296e9e8483109d44af36a701bd8b3f6b8c16a59ebeff059ec68cd77d2629  lumera_v1.23.0-hotfix.1_linux_amd64.tar.gz" | sha256sum -c -
```

**Beklenen:** `lumera_v1.23.0-hotfix.1_linux_amd64.tar.gz: OK`. `OK` değilse devam etme.

```bash
tar -xvzf lumera_v1.23.0-hotfix.1_linux_amd64.tar.gz
```

```bash
chmod +x lumerad
```

```bash
mkdir -p $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin
```

```bash
mkdir -p $HOME/.lumera/lib/v1.23.0-hotfix.1
```

```bash
cp libwasmvm.x86_64.so $HOME/.lumera/lib/v1.23.0-hotfix.1/
```

```bash
cp lumerad $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/lumerad
```

Binary'nin kütüphaneyi `/usr/lib`'deki eski kopya yerine kendi klasöründen yüklemesi için:

```bash
patchelf --force-rpath --set-rpath $HOME/.lumera/lib/v1.23.0-hotfix.1 $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/lumerad
```

Kontrol:

```bash
ldd $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/lumerad | grep wasm
```

**Beklenen:**
```
libwasmvm.x86_64.so => /root/.lumera/lib/v1.23.0-hotfix.1/libwasmvm.x86_64.so
```

```bash
env -u LD_LIBRARY_PATH $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/lumerad version
```

**Beklenen:** `1.23.0-hotfix.1`

```bash
ls -l $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/
```

**Beklenen:**
```
-rwxr-xr-x 1 root root ... lumerad
```

---

## 3) Hazırlığı doğrula (hâlâ v1.23.0 çalışıyor olmalı)

```bash
readlink -f $HOME/.lumera/cosmovisor/current
```

**Beklenen:** `/root/.lumera/cosmovisor/upgrades/v1.23.0` (**değişmemeli**)

```bash
lumerad version
```

**Beklenen:** `1.23.0`

Yöntem A kullandıysan watcher da çalışıyor olmalı:

```bash
systemctl is-active lumera-upgrade-watch
```

**Beklenen:** `active`. Sunucu yeniden başlarsa watcher durur, menüyü tekrar çalıştır.

---

## 4) Yükseklikte (8414000)

Logları izle:

```bash
sudo journalctl -u lumerad -f -o cat
```

**Beklenen sıra:**
1. `UPGRADE "v1.23.0-hotfix.1" NEEDED at height: 8414000`: node durur
2. Cosmovisor `current`'ı yeni binary'e çevirir ve başlatır
3. `running app ... path=/root/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1/bin/lumerad`
4. Bloklar yeniden ilerler

Watcher loglarını izlemek istersen: `sudo journalctl -u lumera-upgrade-watch -f -o cat`

### Cosmovisor kendi geçmezse (acil)

> Sadece node 8414000'da durduysa ve ~1-2 dakika geçtiği halde yeni binary'e geçilmediyse kullan.

```bash
sudo systemctl stop lumerad
```

```bash
ln -sfn $HOME/.lumera/cosmovisor/upgrades/v1.23.0-hotfix.1 $HOME/.lumera/cosmovisor/current
```

```bash
$HOME/.lumera/cosmovisor/current/bin/lumerad version
```

**Beklenen:** `1.23.0-hotfix.1`

```bash
sudo systemctl start lumerad
```

---

## 5) Upgrade sonrası kontrol

```bash
lumerad version
```

**Beklenen:** `1.23.0-hotfix.1`

```bash
lumerad status --node http://localhost:21657 | jq '.sync_info // .SyncInfo | {latest_block_height, catching_up}'
```

**Beklenen:** yükseklik 8414000'ın üzerinde ve `catching_up: false`

```bash
lumerad q staking validator lumeravaloper1v7xlpgwuxkple4z3l0q32dpa0f6x7rsgay08d0 --node http://localhost:21657 | grep -E "status|jailed"
```

**Beklenen:** `status: BOND_STATUS_BONDED` (jailed görünmemeli)

SuperNode (sn-manager ayrı çalışır, upgrade'den etkilenmez, ama kontrol et):

```bash
sudo journalctl -u sn-manager -n 30 --no-pager
```

```bash
lumerad q supernode get-supernode lumeravaloper1v7xlpgwuxkple4z3l0q32dpa0f6x7rsgay08d0 --node http://localhost:21657 | tail -8
```

Node halt olurken SuperNode loglarında bağlantı hataları görülebilir. Node geri gelince bunların kesilmesi beklenir. Kesilmezse `sudo systemctl restart sn-manager`.

---

## 6) Sorun giderme

| Belirti | Neden | Çözüm |
|---|---|---|
| `BINARY UPDATED BEFORE TRIGGER` | Yükseklikten önce `current` yeni binary'e çevrilmiş | `sudo systemctl stop lumerad`, sonra `ln -sfn $HOME/.lumera/cosmovisor/upgrades/v1.23.0 $HOME/.lumera/cosmovisor/current`, sonra `sudo systemctl start lumerad` |
| `undefined symbol` / libwasmvm hatası | RPATH ayarlanmamış, `/usr/lib`'deki eski kütüphane yükleniyor | Adım 2'deki `patchelf` komutunu çalıştır ve `ldd ... \| grep wasm` ile kontrol et |
| `lumerad version` yanlış sürüm gösteriyor | `/root/go/bin/lumerad` cosmovisor dışı bir binary'e işaret ediyor | `ln -sfn $HOME/.lumera/cosmovisor/current/bin/lumerad /root/go/bin/lumerad` |
| Oy işleminde `account ... not found` | Eski `wallet` anahtarıyla işlem yapılıyor | `--from wallet-evm` kullan |

---

**Değişiklikler:**
- v1.23.0 → v1.23.0-hotfix.1
- Oylama: proposal 12 → 18, `--from wallet` → `--from wallet-evm` (EVM migrasyonu sonrası), gas ayarı duyuruya göre `1.5` / `0.025ulume`
- Dizinler: `upgrades/v1.23.0-hotfix.1/bin/` ve `lib/v1.23.0-hotfix.1/`
- Yeni adımlar: SHA256 doğrulaması, `patchelf` ile izole libwasmvm, `install.sh` uyarısı
