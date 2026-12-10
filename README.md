# R36S Bitcoin Miner v1.0

A hobby Bitcoin solo miner for the **R36S** handheld (RK3326, ArkOS 2.0, 640x480).
Pure Python 3 standard library plus a tiny C library that uses the ARMv8 SHA hardware instructions.
It draws a full-screen pixel-art miner on the handheld's own screen and is controlled with the game buttons.

> **Honest warning:** this is a toy. The handheld does roughly 1-2 MH/s, so the chance of finding a
> Bitcoin block is practically zero. Run it for fun, not for profit.

## Features
* Real Bitcoin stratum mining (version rolling, extranonce, difficulty handling) via `stratum.ckpool.org:3333` (CKPool solo, 2% fee if a block is ever found)
* ARMv8 SHA-256 hardware acceleration with automatic fallback to C / pure Python
* Live screen: hash rate, temperature, stage, best difficulty, accepted/rejected shares, uptime, battery
* **10-stage thermal control**: the hotter the device, the fewer cores and the lower the speed
* **Adjustable MAX speed** (500-5000 KH/s) with the D-pad, saved between runs
* Safety stops: full stop at 65 C, 10 minute rest after staying at 60 C, rest at battery <= 20% (resumes at 25%)
* Safe exit with START or SELECT

## Install
1. Copy `BTC_Miner.sh` and the `btc_miner` folder to the ArkOS `ports` folder.
2. Open `btc_miner/wallet.txt` and replace the text with **your own** Bitcoin address (bc1q...). One line, nothing else.
3. Start "BTC_Miner" from the ports menu.

## Controls
| Button | Action |
|---|---|
| D-pad Up / Down | MAX speed +/- 500 KH/s (500 to 5000, saved in `speed.txt`) |
| START or SELECT | exit |

## Tips for safe use
* Start with MAX at **500** and watch the temperature for the first hour.
* Use a cool, hard surface or a window sill with airflow; never on cloth, a bed or a blanket.
* The handheld has no charge limiter. Do not leave it running unattended on a charger for hours, and stop if the battery swells.
* You use this software at your own risk.

## Files
* `miner.py` - main program (UI, stratum client, thermal control)
* `libsha_hw.so`, `libsha_c.so`, `sha256d.c` - SHA-256d scanner (hardware version, plain C version and the C source)
* `speed.txt` - saved MAX speed
* `wallet.txt` - your Bitcoin address

## License and credits
See `LICENSE`. Made by wanu0306 together with Claude (Anthropic) and Gemini (Google).
You may get it only from the official GitHub link.

## Roadmap
- Planned: optional VerusCoin (VRSC) mining as an experimental feature in a future update.
  No promises on timing. VerusHash runs hotter than Bitcoin mining on this handheld.

## Support
This is a free hobby project and it earns almost nothing, so please don't expect profit.
If you enjoy it and want to support future updates, you can donate here (thank you!):

- Bitcoin (BTC): `bc1q2r5rkd3xfw8tyqu4et7m9xa8a3s2fdt47x557n`
- Verus (VRSC): `R9NVxRVwAMCWiVDxtZDtyZvucAS3LuDMRt`

---
## 한국어 요약
R36S 게임기용 취미 비트코인 솔로 채굴기 v1.0입니다. 설치: `BTC_Miner.sh`와 `btc_miner` 폴더를 `ports`에 복사하고,
`btc_miner/wallet.txt`의 영어 안내문을 **본인 bc1q 주소로 교체**하세요. 방향키 위/아래로 최대 속도(500~5000)를 조절하고,
START 또는 SELECT로 종료합니다. 10단계 온도 제어와 배터리/온도 안전 정지가 들어 있습니다.
처음에는 MAX 500으로 시작해 온도를 지켜보세요. 수익은 사실상 없으니 재미로만 쓰세요.

앞으로 VRSC 채굴을 실험 기능으로 추가할 계획이에요(일정 미정). 마음에 드시면 위 주소로 후원해 주세요. 큰 힘이 됩니다.
