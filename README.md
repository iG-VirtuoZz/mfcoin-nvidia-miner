# mfcoin-nvidia-miner

Mineur CUDA pour MFCoin 2.0, cartes NVIDIA (RTX 20, 30, 40, 50). Le mineur officiel avec un noyau SHA-256 plus rapide.
Ubuntu 22.04 ou plus récent, HiveOS. Comme pour le mineur officiel, il faut un node lancé avec `--enable-pow-rpc`.

## Essayer (2 minutes)

```
wget https://github.com/iG-VirtuoZz/mfcoin-nvidia-miner/releases/latest/download/mfcoin-nvidia-miner
chmod +x mfcoin-nvidia-miner
./mfcoin-nvidia-miner --validate-only
./mfcoin-nvidia-miner --device 0 --iterations 1024 --seconds 30
```

La 3e ligne vérifie que la carte calcule juste. La 4e est un banc de 30 s sur la 1re carte, sans rien miner : la vitesse s'affiche à la fin (`sustained … GH/s`).

## Miner

Une commande par carte (`--device 0`, `--device 1`…) :

```
./mfcoin-nvidia-miner --device 0 --iterations 1024 --rpc http://127.0.0.1:10091
```

## Vitesse

Banc de 45 s, mêmes cartes, mêmes réglages, contre OrcoMiner 1.0.1 :

| Carte | Ce mineur | OrcoMiner 1.0.1 | Vitesse |
|---|---|---|---|
| RTX 3070 | 5,29 GH/s · 103 W | 4,40 GH/s · 84 W | +20 % |
| RTX 4070 | 7,67 GH/s | 6,38 GH/s | +20 % |
| RTX 2080 | 4,27 GH/s · 78 W | 3,68 GH/s · 65 W | +16 % |
| RTX 2080 SUPER | 4,52 GH/s · 89 W | 3,88 GH/s · 78 W | +16 % |
| RTX 5060 Ti | 6,01 GH/s · 96 W | 5,61 GH/s · 78 W | +7 % |
| RTX 4070 SUPER | 7,67 GH/s · 130 W | 7,26 GH/s · 113 W | +6 % |

Plus rapide, mais la carte consomme un peu plus : au watt près, c'est proche.

Code source du noyau : https://gist.github.com/iG-VirtuoZz/b643150077a3a371cbbc72f0f2f9c386

0 % de frais. Dons MFC : `0x9217484751ec4ef47b367496849e4e881b8d97c10cdd704a0fe3abed0261ff5d`
