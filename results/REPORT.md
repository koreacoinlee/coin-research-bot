# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2027-01-01** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합), 하루 이상 떨어진 별개 기회 3번 이상 · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `20fa805145` | ✅ 85일 | ⬜ +16% 중 0% | ⬜ -4.7% | ✅ 12회 / 기회 5번 | ✅ +39.7%p | ✅ -6% | ✅ 통과 | 5/7 |
| `2439726ead` | ✅ 85일 | ⬜ +16% 중 5% | ⬜ -7.1% | ✅ 12회 / 기회 3번 | ✅ +37.1%p | ✅ -14% | ✅ 통과 | 5/7 |
| `cdcac84052` | ✅ 84일 | ⬜ +16% 중 -9% | ⬜ -9.1% | ✅ 27회 / 기회 7번 | ✅ +34.3%p | ✅ -12% | ✅ 통과 | 5/7 |
| `7ba6000391` | ✅ 84일 | ⬜ +16% 중 -3% | ⬜ -4.9% | ✅ 23회 / 기회 9번 | ✅ +38.1%p | ✅ -11% | ✅ 통과 | 5/7 |
| `cba03c6a1a` | ✅ 84일 | ⬜ +16% 중 0% | ⬜ -6.6% | ✅ 15회 / 기회 6번 | ✅ +36.4%p | ✅ -9% | ✅ 통과 | 5/7 |
| `88b03c3bd9` | ✅ 84일 | ⬜ +16% 중 -18% | ⬜ -5.0% | ✅ 10회 / 기회 6번 | ✅ +38.0%p | ✅ -8% | ✅ 통과 | 5/7 |
| `fd1c453679` | ✅ 83일 | ⬜ +16% 중 -9% | ⬜ -9.9% | ✅ 21회 / 기회 6번 | ✅ +32.4%p | ✅ -12% | ✅ 통과 | 5/7 |
| `4f7cd897f0` | ✅ 82일 | ⬜ +16% 중 0% | ⬜ -7.3% | ✅ 13회 / 기회 6번 | ✅ +35.4%p | ✅ -12% | ✅ 통과 | 5/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **BTC 30개 · ETH 29개 · SOL 7개 · XRP 1개**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-12-31 12:00 UTC
- 651세대 진화, 전략 36,704개 평가
- 576세대 진화, 전략 67,199개 평가
- 튼튼함 심사: 4개 시도 → 3개 통과 (탈락 사유: 코인일관성 1, 이웃파라미터 1)
- 새로 명예의 전당 입성: 3개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.83)
- 퇴출: e76882e649, 55c2ba6c17, 2391400f7b

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.81 | 0.82 | +11.6% | -21.4% | -2.0% / 보유 -44.4% (85일) | BTC·ETH | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `f00b4a37e3` | 2026-10-08 | 2.13 | 1.60 | 0.08 | -1.4% | -26.6% | -2.5% / 보유 -44.4% (85일) | BTC·ETH | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 3 | `7ba6000391` | 2026-10-09 | 1.81 | 2.07 | 0.31 | +4.7% | -17.9% | -4.9% / 보유 -43.0% (84일) | BTC·ETH | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 4 | `3e0a3dbb31` | 2026-10-11 | 2.01 | 1.93 | 0.22 | +1.6% | -15.1% | -5.8% / 보유 -42.9% (82일) | BTC | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 5 | `4ca2bafdac` | 2026-10-27 | 1.56 | 2.50 | 0.53 | +7.4% | -17.4% | -2.4% / 보유 -37.6% (66일) | BTC·ETH | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 6 | `20fa805145` | 2026-10-08 | 1.86 | 1.68 | 0.40 | +4.4% | -16.3% | -4.7% / 보유 -44.4% (85일) | BTC | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 7 | `ae82267119` | 2026-10-09 | 1.94 | 1.40 | 0.42 | +4.8% | -15.2% | -0.7% / 보유 -42.3% (84일) | BTC | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 8 | `6f3685817a` | 2026-10-10 | 1.86 | 1.36 | 0.09 | -0.8% | -16.9% | -1.4% / 보유 -42.7% (82일) | BTC·ETH | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 9 | `2439726ead` | 2026-10-08 | 1.69 | 1.93 | -0.08 | -4.5% | -21.9% | -7.1% / 보유 -44.2% (85일) | BTC·ETH·SOL | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 10 | `cba03c6a1a` | 2026-10-09 | 1.70 | 1.94 | 0.22 | +1.5% | -18.3% | -6.6% / 보유 -43.0% (84일) | BTC·ETH | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 11 | `114ad67d25` | 2026-10-11 | 2.01 | 1.65 | 0.03 | -2.1% | -26.3% | -7.7% / 보유 -42.9% (82일) | BTC·ETH | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 12 | `5ade91c3ae` | 2026-10-13 | 1.70 | 1.40 | 0.59 | +8.0% | -8.8% | -1.2% / 보유 -42.0% (80일) | BTC·ETH | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 13 | `d7fb6c9904` | 2026-10-11 | 1.97 | 1.88 | -0.29 | -10.0% | -26.6% | -10.5% / 보유 -42.9% (82일) | BTC·ETH | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 14 | `6335aeebf2` | 2026-10-10 | 1.94 | 1.59 | -0.19 | -4.7% | -22.5% | -7.3% / 보유 -42.7% (82일) | BTC·ETH | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 15 | `4f7cd897f0` | 2026-10-10 | 2.14 | 1.32 | -0.04 | -2.0% | -22.5% | -7.3% / 보유 -42.7% (82일) | BTC·ETH | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 16 | `030e70f004` | 2026-10-10 | 1.87 | 1.30 | -0.63 | -10.5% | -20.4% | -5.4% / 보유 -42.7% (82일) | ETH | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 17 | `b12dd3fbc7` | 2026-10-09 | 1.74 | 1.54 | 0.14 | -1.5% | -30.2% | -7.5% / 보유 -43.4% (84일) | BTC·ETH | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 18 | `cdcac84052` | 2026-10-09 | 1.77 | 1.66 | -0.15 | -3.3% | -21.6% | -9.1% / 보유 -43.4% (84일) | BTC·ETH·SOL | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 19 | `ed518e2f80` | 2026-10-11 | 1.98 | 1.42 | -0.19 | -5.8% | -21.3% | -8.3% / 보유 -42.9% (82일) | BTC·ETH | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 20 | `a180e45b08` | 2026-12-28 | 1.57 | 1.72 | -1.05 | -14.4% | -27.8% | -0.6% / 보유 -2.4% (4일) | ETH | 진입: ma_cross_up(fast=3, slow=29, kind=sma) AND donchian_break(n=13) AND ma_cross_up(fast=47, slow=196, kind=sma) | 청산: bars_held(n=19) OR rsi_above(n=20, th=85) | 익절 25.7% |
| 21 | `064d08c047` | 2026-12-27 | 1.46 | 1.80 | 0.52 | +6.0% | -13.2% | -1.8% / 보유 -1.9% (5일) | BTC·ETH·SOL | 진입: macd_pos(f=14, s=22, sig=11) AND volume_spike(n=58, mult=2.32) AND ma_cross_up(fast=27, slow=139, kind=sma) | 청산: bars_held(n=23) OR price_below_ma(n=55, kind=sma) | 익절 6.4% |
| 22 | `88b03c3bd9` | 2026-10-09 | 1.82 | 1.16 | -0.32 | -3.4% | -23.4% | -5.0% / 보유 -43.0% (84일) | BTC·ETH·SOL | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 23 | `fd1c453679` | 2026-10-10 | 1.97 | 1.52 | 0.01 | -1.6% | -23.1% | -9.9% / 보유 -42.3% (83일) | BTC·ETH·SOL | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 24 | `f59edfd496` | 2026-12-26 | 1.54 | 1.63 | 0.08 | -1.7% | -21.0% | 관망 +0.0% / 보유 -4.0% (6일) | 관망 | 진입: price_above_ma(n=73, kind=ema) AND volume_spike(n=53, mult=3.58) | 청산: ma_cross_down(fast=6, slow=125, kind=sma) | 손절 12.0% / 익절 13.3% / 트레일링 11.6% |
| 25 | `9e03211fc9` 🆕 | 2027-01-01 | 1.28 | 1.77 | -0.57 | -5.8% | -23.3% | - | - | 진입: ma_cross_up(fast=46, slow=132, kind=sma) AND donchian_break(n=23) | 청산: bars_held(n=10) | 손절 18.1% / 익절 13.3% / 트레일링 28.1% |
| 26 | `938d7dde4e` | 2026-12-28 | 1.69 | 1.34 | 0.32 | +4.3% | -14.4% | -1.2% / 보유 -2.4% (4일) | BTC·ETH | 진입: volume_spike(n=38, mult=2.99) AND donchian_break(n=82) AND macd_pos(f=13, s=59, sig=6) | 청산: ma_cross_down(fast=21, slow=118, kind=sma) | 손절 4.8% / 익절 40.2% |
| 27 | `14cb4bc8fe` | 2026-12-26 | 1.54 | 1.45 | -0.17 | -2.9% | -10.0% | -0.6% / 보유 -4.0% (6일) | ETH | 진입: ma_cross_up(fast=40, slow=192, kind=sma) AND macd_pos(f=7, s=19, sig=6) AND volume_spike(n=27, mult=3.23) | 청산: price_below_ma(n=22, kind=ema) OR rsi_above(n=16, th=85) OR bars_held(n=44) | 익절 26.4% |
| 28 | `aed17e9889` | 2026-12-28 | 1.40 | 1.57 | 0.51 | +6.6% | -15.0% | -1.1% / 보유 -2.4% (4일) | 관망 | 진입: macd_pos(f=13, s=57, sig=12) AND volume_spike(n=18, mult=3.82) | 청산: price_below_ma(n=42, kind=sma) OR bars_held(n=35) | 손절 11.8% |
| 29 | `a4185ee248` | 2026-12-30 | 1.25 | 1.69 | 0.58 | +7.4% | -10.6% | -0.0% / 보유 +2.2% (2일) | 관망 | 진입: volume_spike(n=46, mult=3.75) AND macd_pos(f=5, s=29, sig=13) AND donchian_break(n=29) | 청산: donchian_low_break(n=31) OR price_below_ma(n=60, kind=sma) | 익절 6.2% |
| 30 | `e33620715e` | 2026-12-31 | 1.43 | 1.47 | 0.66 | +8.8% | -16.2% | -0.7% / 보유 +0.8% (1일) | BTC | 진입: macd_pos(f=14, s=45, sig=6) AND volume_spike(n=43, mult=3.24) AND donchian_break(n=51) | 청산: bars_held(n=34) | 손절 14.8% / 익절 30.8% |
| 31 | `773021ca6c` | 2026-12-29 | 1.46 | 1.39 | -1.02 | -15.0% | -22.0% | -1.2% / 보유 +1.5% (3일) | BTC·ETH | 진입: low_volatility(n=14, q=0.69) AND donchian_break(n=58) | 청산: price_below_ma(n=59, kind=sma) OR ma_cross_down(fast=36, slow=169, kind=sma) | 손절 4.4% / 익절 58.9% |
| 32 | `8986bf46f5` 🆕 | 2027-01-01 | 1.47 | 1.34 | -1.04 | -13.4% | -22.6% | - | - | 진입: ma_cross_up(fast=47, slow=178, kind=sma) AND donchian_break(n=58) AND volume_spike(n=50, mult=1.46) | 청산: bars_held(n=38) OR donchian_low_break(n=20) | 손절 15.2% / 트레일링 15.7% |
| 33 | `5da0f1aaa6` | 2026-12-30 | 1.32 | 1.44 | -0.06 | -0.7% | -10.1% | -1.2% / 보유 +2.2% (2일) | BTC·ETH | 진입: ma_cross_up(fast=27, slow=138, kind=sma) AND macd_pos(f=14, s=57, sig=13) AND volume_spike(n=33, mult=3.4) | 청산: ma_cross_down(fast=27, slow=34, kind=ema) OR donchian_low_break(n=10) | 손절 9.6% / 트레일링 29.1% |
| 34 | `634d5ebabf` | 2026-12-31 | 1.25 | 1.51 | -0.82 | -17.2% | -32.9% | -0.6% / 보유 +0.8% (1일) | ETH | 진입: donchian_break(n=56) AND ma_cross_up(fast=34, slow=89, kind=sma) | 청산: ma_cross_down(fast=43, slow=117, kind=ema) | 손절 6.8% / 익절 27.5% |
| 35 | `6ba810fb07` | 2026-12-26 | 1.49 | 1.27 | -0.23 | -5.8% | -19.8% | -1.2% / 보유 -4.0% (6일) | BTC·ETH | 진입: donchian_break(n=57) AND volume_spike(n=43, mult=3.0) | 청산: ma_cross_down(fast=31, slow=173, kind=sma) | 손절 9.8% / 익절 24.4% |
| 36 | `2f4b445552` | 2026-12-29 | 1.35 | 1.36 | -0.80 | -11.7% | -24.8% | 관망 +0.0% / 보유 +1.5% (3일) | 관망 | 진입: ma_cross_up(fast=50, slow=156, kind=sma) AND volume_spike(n=38, mult=3.88) | 청산: price_below_ma(n=145, kind=sma) OR ma_cross_down(fast=19, slow=169, kind=sma) | 익절 32.5% |
| 37 | `bbcfacf5ce` | 2026-12-29 | 1.36 | 1.35 | 0.20 | +0.3% | -16.5% | 관망 +0.0% / 보유 +1.5% (3일) | 관망 | 진입: ma_cross_up(fast=45, slow=77, kind=ema) AND momentum_pos(n=59, th=0.074) AND volume_spike(n=58, mult=3.43) | 청산: ma_cross_down(fast=46, slow=20, kind=sma) | 익절 30.2% |
| 38 | `6553329b7b` | 2026-12-27 | 1.41 | 1.29 | -0.56 | -19.9% | -37.9% | -2.2% / 보유 -1.9% (5일) | BTC·ETH·XRP·SOL | 진입: macd_pos(f=6, s=31, sig=5) AND volume_spike(n=53, mult=2.13) | 청산: donchian_low_break(n=24) | 손절 3.6% / 트레일링 8.1% |
| 39 | `36c08b4767` | 2026-12-27 | 1.25 | 1.44 | -0.26 | -7.8% | -25.5% | -2.4% / 보유 -1.9% (5일) | BTC·ETH·SOL | 진입: macd_pos(f=11, s=29, sig=10) AND price_above_ma(n=183, kind=sma) | 청산: bars_held(n=18) |
| 40 | `ba177eba55` 🆕 | 2027-01-01 | 1.33 | 1.35 | -0.67 | -7.9% | -22.2% | - | - | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.008) | 청산: price_below_ma(n=55, kind=sma) OR rsi_above(n=5, th=88) OR price_below_ma(n=135, kind=ema) | 손절 28.1% / 익절 27.3% / 트레일링 24.2% |
| 41 | `b7a4d44e2a` | 2026-12-31 | 1.17 | 1.42 | 0.53 | +4.9% | -14.3% | -1.2% / 보유 +0.8% (1일) | BTC·ETH | 진입: donchian_break(n=76) AND macd_pos(f=11, s=24, sig=7) AND volume_spike(n=27, mult=1.36) | 청산: bars_held(n=6) OR donchian_low_break(n=21) | 손절 7.6% / 익절 53.4% |
| 42 | `d6be9748b7` | 2026-12-30 | 1.22 | 1.32 | 1.23 | +15.6% | -8.3% | 관망 +0.0% / 보유 +2.2% (2일) | 관망 | 진입: donchian_break(n=83) AND volume_spike(n=20, mult=3.61) AND momentum_pos(n=47, th=0.015) | 청산: price_below_ma(n=108, kind=ema) OR bars_held(n=43) | 트레일링 23.7% |
| 43 | `b039f2e9dd` | 2026-12-24 | 1.73 | 1.59 | -0.11 | -3.4% | -23.1% | 관망 +0.0% / 보유 +2.8% (8일) | 관망 | 진입: ma_cross_up(fast=8, slow=144, kind=ema) AND macd_pos(f=14, s=111, sig=10) AND ma_cross_up(fast=37, slow=192, kind=ema) | 청산: price_below_ma(n=33, kind=ema) OR rsi_above(n=25, th=79) OR donchian_low_break(n=7) | 손절 6.7% / 익절 27.3% |
| 44 | `bebc0f755b` | 2026-12-22 | 1.70 | 1.59 | -0.71 | -8.7% | -14.1% | -0.7% / 보유 +4.6% (10일) | BTC | 진입: volume_spike(n=52, mult=3.303) AND ma_cross_up(fast=7, slow=56, kind=ema) AND ma_cross_up(fast=48, slow=170, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR rsi_above(n=20, th=86) | 익절 18.6% / 트레일링 14.0% |
| 45 | `1ece12d1a1` | 2026-12-22 | 1.92 | 1.32 | 1.49 | +17.3% | -7.9% | 관망 +0.0% / 보유 +4.6% (10일) | 관망 | 진입: volume_spike(n=65, mult=3.857) AND ma_cross_up(fast=7, slow=56, kind=ema) AND donchian_break(n=45) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=20, th=86) | 익절 18.6% |

비교 기준(단순 보유) 샤프 — 학습 0.99 · 검증 0.83 · 시험 -1.27

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.