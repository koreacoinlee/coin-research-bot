# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2026-11-30** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합) · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `20fa805145` | ⬜ 54일 | ⬜ +11% 중 0% | ⬜ -3.5% | ✅ 10회 | ✅ +31.5%p | ✅ -6% | ✅ 통과 | 4/7 |
| `cdcac84052` | ⬜ 53일 | ⬜ +11% 중 0% | ⬜ -4.8% | ✅ 18회 | ✅ +28.9%p | ✅ -7% | ✅ 통과 | 4/7 |
| `7ba6000391` | ⬜ 52일 | ⬜ +11% 중 0% | ⬜ -1.6% | ✅ 11회 | ✅ +31.7%p | ✅ -7% | ✅ 통과 | 4/7 |
| `cba03c6a1a` | ⬜ 52일 | ⬜ +11% 중 0% | ⬜ -4.8% | ✅ 12회 | ✅ +28.5%p | ✅ -9% | ✅ 통과 | 4/7 |
| `fd1c453679` | ⬜ 52일 | ⬜ +11% 중 0% | ⬜ -6.6% | ✅ 14회 | ✅ +25.9%p | ✅ -9% | ✅ 통과 | 4/7 |
| `08a39b7267` | ⬜ 52일 | ⬜ +11% 중 0% | ⬜ -6.9% | ✅ 10회 | ✅ +25.6%p | ✅ -11% | ✅ 통과 | 4/7 |
| `d7fb6c9904` | ⬜ 50일 | ⬜ +11% 중 0% | ⬜ -6.4% | ✅ 14회 | ✅ +26.7%p | ✅ -9% | ✅ 통과 | 4/7 |
| `f7e00c6fe8` | ⬜ 54일 | ⬜ +11% 중 0% | ⬜ +0.0% | ⬜ 0회 | ✅ +34.9%p | ✅ 0% | ✅ 통과 | 3/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **없음 (모든 전략 관망 중)**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-11-30 04:00 UTC
- 583세대 진화, 전략 34,870개 평가
- 644세대 진화, 전략 67,046개 평가
- 튼튼함 심사: 0개 시도 → 0개 통과
- 새로 명예의 전당 입성: 0개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.65)

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.74 | 0.79 | +10.7% | -22.0% | 관망 +0.0% / 보유 -34.9% (54일) | 관망 | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `f00b4a37e3` | 2026-10-08 | 2.10 | 1.57 | 0.49 | +7.2% | -29.2% | 관망 +0.0% / 보유 -34.9% (54일) | 관망 | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 3 | `7ba6000391` | 2026-10-09 | 1.86 | 1.98 | 0.42 | +7.4% | -15.9% | -1.6% / 보유 -33.3% (52일) | 관망 | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 4 | `3e0a3dbb31` | 2026-10-11 | 2.15 | 1.98 | 0.32 | +2.8% | -16.1% | -4.6% / 보유 -33.1% (50일) | 관망 | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 5 | `ae82267119` | 2026-10-09 | 1.94 | 1.64 | 0.43 | +6.3% | -17.9% | 관망 +0.0% / 보유 -32.5% (52일) | 관망 | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 6 | `cba03c6a1a` | 2026-10-09 | 1.74 | 2.24 | 0.19 | +2.2% | -19.4% | -4.8% / 보유 -33.3% (52일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 7 | `20fa805145` | 2026-10-08 | 1.90 | 1.75 | 0.41 | +6.1% | -18.9% | -3.5% / 보유 -34.9% (54일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 8 | `5ade91c3ae` | 2026-10-13 | 1.67 | 1.72 | 0.76 | +11.7% | -11.0% | 관망 +0.0% / 보유 -32.1% (49일) | 관망 | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 9 | `6f3685817a` | 2026-10-10 | 1.87 | 1.40 | 0.31 | +2.7% | -16.9% | 관망 +0.0% / 보유 -32.9% (51일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 10 | `2439726ead` | 2026-10-08 | 1.72 | 1.88 | -0.05 | -4.2% | -23.7% | -5.9% / 보유 -34.7% (53일) | 관망 | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 11 | `cdcac84052` | 2026-10-09 | 1.80 | 1.78 | 0.15 | +3.8% | -21.9% | -4.8% / 보유 -33.7% (53일) | 관망 | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 12 | `114ad67d25` | 2026-10-11 | 2.06 | 1.58 | -0.02 | -3.3% | -27.4% | -5.1% / 보유 -33.1% (50일) | 관망 | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 13 | `4ca2bafdac` | 2026-10-27 | 1.55 | 2.19 | 0.51 | +7.5% | -18.8% | 관망 +0.0% / 보유 -27.0% (35일) | 관망 | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 14 | `b12dd3fbc7` | 2026-10-09 | 1.80 | 1.55 | 0.19 | -0.4% | -30.1% | -2.9% / 보유 -33.7% (53일) | 관망 | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 15 | `4f7cd897f0` | 2026-10-10 | 2.22 | 1.39 | 0.12 | +1.0% | -23.9% | -5.5% / 보유 -32.9% (51일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 16 | `d7fb6c9904` | 2026-10-11 | 1.99 | 1.68 | -0.11 | -5.5% | -27.1% | -6.4% / 보유 -33.1% (50일) | 관망 | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 17 | `6335aeebf2` | 2026-10-10 | 1.98 | 1.61 | -0.00 | -2.1% | -23.9% | -5.5% / 보유 -32.9% (51일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 18 | `88b03c3bd9` | 2026-10-09 | 1.82 | 1.28 | -0.36 | -2.9% | -23.4% | -1.2% / 보유 -33.3% (52일) | 관망 | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 19 | `fd1c453679` | 2026-10-10 | 2.00 | 1.70 | 0.11 | +0.0% | -23.3% | -6.6% / 보유 -32.5% (52일) | 관망 | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 20 | `404256e1c1` | 2026-11-24 | 1.70 | 1.51 | 0.58 | +8.7% | -16.4% | 관망 +0.0% / 보유 -2.7% (6일) | 관망 | 진입: macd_pos(f=17, s=34, sig=6) AND volume_spike(n=44, mult=1.39) AND ma_cross_up(fast=47, slow=187, kind=ema) | 청산: bars_held(n=13) OR price_below_ma(n=17, kind=ema) |
| 21 | `030e70f004` | 2026-10-10 | 1.93 | 1.27 | -0.38 | -7.8% | -20.9% | -4.2% / 보유 -32.9% (51일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 22 | `84fcd77045` | 2026-10-12 | 1.42 | 1.68 | 0.20 | +1.8% | -12.2% | -3.9% / 보유 -33.3% (50일) | 관망 | 진입: volume_spike(n=15, mult=3.069) AND momentum_pos(n=17, th=0.01) AND volume_spike(n=10, mult=2.61) | 청산: bars_held(n=12) OR ma_cross_down(fast=6, slow=109, kind=sma) | 손절 28.0% / 익절 29.1% / 트레일링 28.7% |
| 23 | `ed518e2f80` | 2026-10-11 | 2.02 | 1.28 | 0.01 | -2.7% | -22.1% | -5.8% / 보유 -33.1% (50일) | 관망 | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 24 | `481633c95e` | 2026-11-24 | 2.08 | 1.07 | -0.37 | -6.1% | -19.0% | 관망 +0.0% / 보유 -2.7% (6일) | 관망 | 진입: macd_pos(f=23, s=54, sig=12) AND volume_spike(n=19, mult=3.152) AND price_above_ma(n=232, kind=ema) | 청산: price_below_ma(n=56, kind=sma) OR ma_cross_down(fast=51, slow=150, kind=sma) | 익절 46.7% / 트레일링 9.4% |
| 25 | `20158f4a24` | 2026-11-25 | 1.83 | 1.30 | 0.35 | +5.6% | -23.7% | 관망 +0.0% / 보유 -0.1% (5일) | 관망 | 진입: ma_cross_up(fast=38, slow=104, kind=ema) AND macd_pos(f=12, s=23, sig=10) AND rsi_below(n=2, th=40) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=11, th=88) OR bars_held(n=56) | 익절 27.1% |
| 26 | `c8693cdfa2` | 2026-11-24 | 1.80 | 1.31 | -0.42 | -5.8% | -14.6% | 관망 +0.0% / 보유 -2.7% (6일) | 관망 | 진입: macd_pos(f=21, s=26, sig=12) AND volume_spike(n=20, mult=3.173) AND donchian_break(n=58) | 청산: price_below_ma(n=58, kind=sma) OR ma_cross_down(fast=51, slow=150, kind=sma) OR donchian_low_break(n=19) | 익절 46.7% / 트레일링 20.7% |
| 27 | `08a39b7267` | 2026-10-10 | 1.95 | 1.45 | -0.23 | -5.9% | -21.2% | -6.9% / 보유 -32.5% (52일) | 관망 | 진입: macd_pos(f=14, s=21, sig=7) AND volume_spike(n=29, mult=3.51) | 청산: price_below_ma(n=51, kind=sma) | 익절 60.8% |
| 28 | `2a3b6ffe45` | 2026-11-28 | 1.63 | 1.42 | 0.12 | +2.6% | -16.2% | 관망 +0.0% / 보유 -0.8% (2일) | 관망 | 진입: volume_spike(n=36, mult=3.5) AND macd_pos(f=19, s=57, sig=7) AND ma_cross_up(fast=15, slow=126, kind=sma) | 청산: price_below_ma(n=49, kind=ema) | 손절 8.8% / 트레일링 13.2% |
| 29 | `75d3042712` | 2026-11-29 | 1.76 | 1.28 | 0.18 | +1.5% | -23.4% | 관망 +0.0% / 보유 -0.0% (1일) | 관망 | 진입: volume_spike(n=18, mult=2.992) AND low_volatility(n=23, q=0.58) | 청산: price_below_ma(n=62, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.2% |
| 30 | `1a5f27d818` | 2026-11-29 | 1.57 | 1.43 | 0.82 | +11.4% | -14.1% | 관망 +0.0% / 보유 -0.0% (1일) | 관망 | 진입: donchian_break(n=60) AND volume_spike(n=47, mult=3.76) | 청산: price_below_ma(n=132, kind=ema) | 손절 4.2% / 익절 37.4% / 트레일링 19.8% |
| 31 | `a9ef9ad230` | 2026-11-27 | 1.43 | 1.53 | 0.50 | +6.0% | -17.7% | 관망 +0.0% / 보유 -1.2% (3일) | 관망 | 진입: momentum_pos(n=105, th=0.017) AND macd_pos(f=9, s=56, sig=9) AND volume_spike(n=14, mult=1.46) | 청산: bars_held(n=13) | 익절 39.7% |
| 32 | `38bbcc0f77` | 2026-11-25 | 1.59 | 1.36 | 0.02 | -2.8% | -15.9% | 관망 +0.0% / 보유 -0.1% (5일) | 관망 | 진입: macd_pos(f=12, s=23, sig=10) AND volume_spike(n=22, mult=3.98) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=11, th=88) OR bars_held(n=56) | 익절 27.1% |
| 33 | `007ab9af27` | 2026-11-27 | 1.64 | 1.31 | -0.20 | -5.3% | -25.9% | 관망 +0.0% / 보유 -3.3% (3일) | 관망 | 진입: low_volatility(n=13, q=0.6) AND donchian_break(n=27) | 청산: price_below_ma(n=26, kind=ema) |
| 34 | `64b2272667` | 2026-11-30 | 1.71 | 1.24 | 0.16 | +1.3% | -23.6% | 관망 +0.0% / 보유 -1.1% (0일) | 관망 | 진입: macd_pos(f=5, s=60, sig=7) AND volume_spike(n=47, mult=2.733) AND volume_spike(n=18, mult=2.61) | 청산: donchian_low_break(n=9) | 익절 17.5% |
| 35 | `39a4969dcd` | 2026-11-29 | 1.51 | 1.40 | 0.56 | +5.2% | -13.6% | 관망 +0.0% / 보유 -0.2% (2일) | 관망 | 진입: donchian_break(n=92) | 청산: bars_held(n=4) | 익절 7.3% |
| 36 | `740a0c14bd` | 2026-11-28 | 1.53 | 1.36 | -0.30 | -3.6% | -17.7% | 관망 +0.0% / 보유 -0.8% (2일) | 관망 | 진입: donchian_break(n=76) AND low_volatility(n=18, q=0.59) | 청산: price_below_ma(n=22, kind=ema) | 손절 15.4% / 익절 27.2% / 트레일링 23.7% |
| 37 | `a11ac587e1` | 2026-11-27 | 1.43 | 1.44 | -0.02 | -3.5% | -20.2% | 관망 +0.0% / 보유 -1.2% (3일) | 관망 | 진입: ma_cross_up(fast=15, slow=182, kind=ema) AND volume_spike(n=22, mult=3.99) | 청산: ma_cross_down(fast=12, slow=120, kind=ema) | 익절 28.7% |
| 38 | `7efbcacdba` | 2026-11-26 | 1.60 | 1.24 | 0.16 | +0.3% | -16.8% | 관망 +0.0% / 보유 -0.8% (4일) | 관망 | 진입: price_above_ma(n=18, kind=sma) AND volume_spike(n=60, mult=3.45) | 청산: donchian_low_break(n=20) | 손절 4.0% / 익절 30.6% |
| 39 | `e732e3a52d` | 2026-11-26 | 1.45 | 1.36 | 0.17 | +0.8% | -16.7% | 관망 +0.0% / 보유 -0.8% (4일) | 관망 | 진입: price_above_ma(n=153, kind=sma) AND volume_spike(n=17, mult=3.51) | 청산: donchian_low_break(n=8) | 손절 12.0% / 익절 30.8% |
| 40 | `8c7efc72fc` | 2026-11-30 | 1.63 | 1.17 | 0.05 | -0.7% | -23.7% | 관망 +0.0% / 보유 -1.1% (0일) | 관망 | 진입: macd_pos(f=5, s=67, sig=7) AND volume_spike(n=58, mult=2.513) AND low_volatility(n=17, q=0.68) | 청산: price_below_ma(n=56, kind=sma) | 익절 17.5% |
| 41 | `5d185e4781` | 2026-11-28 | 1.39 | 1.36 | 0.10 | -0.5% | -27.0% | 관망 +0.0% / 보유 -0.8% (2일) | 관망 | 진입: donchian_break(n=29) AND price_above_ma(n=92, kind=ema) AND volume_spike(n=50, mult=2.23) | 청산: ma_cross_down(fast=29, slow=183, kind=sma) OR bars_held(n=39) | 손절 10.5% / 익절 57.5% / 트레일링 16.8% |
| 42 | `cc2928c6fa` | 2026-11-30 | 1.55 | 1.18 | -0.49 | -7.2% | -22.7% | 관망 +0.0% / 보유 -1.1% (0일) | 관망 | 진입: macd_pos(f=5, s=68, sig=7) AND volume_spike(n=59, mult=2.513) AND volume_spike(n=19, mult=2.747) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=9, th=80) | 익절 17.5% |
| 43 | `b7368702af` | 2026-11-26 | 1.37 | 1.21 | 0.87 | +10.9% | -10.8% | 관망 +0.0% / 보유 -0.8% (4일) | 관망 | 진입: price_above_ma(n=46, kind=ema) AND volume_spike(n=18, mult=3.559) AND low_volatility(n=33, q=0.4) | 청산: price_below_ma(n=58, kind=sma) OR ma_cross_down(fast=5, slow=111, kind=sma) OR ma_cross_down(fast=12, slow=82, kind=ema) | 익절 30.1% |
| 44 | `063f69d8d7` | 2026-11-25 | 1.42 | 1.04 | 0.27 | +0.4% | -11.7% | 관망 +0.0% / 보유 -0.1% (5일) | 관망 | 진입: ma_cross_up(fast=38, slow=111, kind=ema) AND volume_spike(n=11, mult=3.52) AND momentum_pos(n=30, th=0.005) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=11, th=88) | 익절 26.3% |
| 45 | `43ba22956d` | 2026-11-23 | 2.36 | 1.33 | 0.39 | +7.1% | -19.6% | 관망 +0.0% / 보유 -1.6% (8일) | 관망 | 진입: macd_pos(f=3, s=29, sig=16) AND ma_cross_up(fast=36, slow=112, kind=ema) AND ma_cross_up(fast=5, slow=23, kind=ema) | 청산: donchian_low_break(n=9) OR rsi_above(n=25, th=79) OR bars_held(n=21) | 익절 30.4% |

비교 기준(단순 보유) 샤프 — 학습 1.02 · 검증 0.65 · 시험 -1.11

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.