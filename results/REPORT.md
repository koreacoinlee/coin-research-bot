# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2026-12-07** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합) · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `4ca2bafdac` | ⬜ 42일 | ✅ +12% 중 54% | ✅ +2.8% | ✅ 16회 | ✅ +40.8%p | ✅ -6% | ✅ 통과 | 6/7 |
| `20fa805145` | ✅ 61일 | ⬜ +12% 중 0% | ⬜ -3.5% | ✅ 10회 | ✅ +41.3%p | ✅ -6% | ✅ 통과 | 5/7 |
| `f7e00c6fe8` | ✅ 61일 | ⬜ +12% 중 0% | ⬜ +0.0% | ⬜ 0회 | ✅ +44.8%p | ✅ 0% | ✅ 통과 | 4/7 |
| `f00b4a37e3` | ✅ 61일 | ⬜ +12% 중 0% | ⬜ +0.0% | ⬜ 0회 | ✅ +44.8%p | ✅ 0% | ✅ 통과 | 4/7 |
| `2439726ead` | ✅ 60일 | ⬜ +12% 중 0% | ⬜ -5.9% | ⬜ 8회 | ✅ +38.7%p | ✅ -9% | ✅ 통과 | 4/7 |
| `cdcac84052` | ⬜ 60일 | ⬜ +12% 중 0% | ⬜ -4.8% | ✅ 18회 | ✅ +38.9%p | ✅ -7% | ✅ 통과 | 4/7 |
| `7ba6000391` | ⬜ 59일 | ⬜ +12% 중 0% | ⬜ -1.6% | ✅ 11회 | ✅ +41.8%p | ✅ -7% | ✅ 통과 | 4/7 |
| `cba03c6a1a` | ⬜ 59일 | ⬜ +12% 중 0% | ⬜ -4.8% | ✅ 12회 | ✅ +38.5%p | ✅ -9% | ✅ 통과 | 4/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **없음 (모든 전략 관망 중)**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-12-07 00:00 UTC
- 939세대 진화, 전략 45,548개 평가
- 991세대 진화, 전략 87,867개 평가
- 튼튼함 심사: 0개 시도 → 0개 통과
- 새로 명예의 전당 입성: 0개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.56)

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.80 | 0.75 | +9.5% | -22.0% | 관망 +0.0% / 보유 -44.8% (61일) | 관망 | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `7ba6000391` | 2026-10-09 | 1.84 | 2.16 | 0.37 | +6.0% | -15.9% | -1.6% / 보유 -43.3% (59일) | 관망 | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 3 | `4ca2bafdac` | 2026-10-27 | 1.57 | 2.36 | 0.56 | +9.2% | -17.4% | +2.8% / 보유 -38.0% (42일) | 관망 | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 4 | `f00b4a37e3` | 2026-10-08 | 2.11 | 1.41 | 0.43 | +5.4% | -29.2% | 관망 +0.0% / 보유 -44.8% (61일) | 관망 | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 5 | `3e0a3dbb31` | 2026-10-11 | 2.14 | 1.98 | 0.11 | -0.4% | -16.1% | -4.6% / 보유 -43.2% (57일) | 관망 | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 6 | `ae82267119` | 2026-10-09 | 1.91 | 1.61 | 0.36 | +4.5% | -17.9% | 관망 +0.0% / 보유 -42.7% (59일) | 관망 | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 7 | `1af4ac08b4` | 2026-12-06 | 2.34 | 1.56 | -0.10 | -6.1% | -26.2% | 관망 +0.0% / 보유 +11.0% (2일) | 관망 | 진입: volume_spike(n=10, mult=2.004) AND ma_cross_up(fast=32, slow=96, kind=ema) AND macd_pos(f=6, s=46, sig=18) | 청산: bars_held(n=45) OR ma_cross_down(fast=27, slow=92, kind=ema) OR ma_cross_down(fast=11, slow=95, kind=ema) | 손절 24.1% / 익절 21.6% / 트레일링 27.6% |
| 8 | `20fa805145` | 2026-10-08 | 1.83 | 1.75 | 0.28 | +3.6% | -18.9% | -3.5% / 보유 -44.8% (61일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 9 | `cba03c6a1a` | 2026-10-09 | 1.68 | 2.14 | 0.19 | +2.2% | -19.4% | -4.8% / 보유 -43.3% (59일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 10 | `6f3685817a` | 2026-10-10 | 1.89 | 1.30 | 0.11 | -0.6% | -16.9% | 관망 +0.0% / 보유 -43.1% (58일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 11 | `5ade91c3ae` | 2026-10-13 | 1.71 | 1.51 | 0.75 | +10.3% | -10.4% | 관망 +0.0% / 보유 -42.3% (56일) | 관망 | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 12 | `cdcac84052` | 2026-10-09 | 1.83 | 1.71 | 0.13 | +3.5% | -21.9% | -4.8% / 보유 -43.7% (60일) | 관망 | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 13 | `114ad67d25` | 2026-10-11 | 2.07 | 1.50 | -0.02 | -3.3% | -27.4% | -5.1% / 보유 -43.2% (57일) | 관망 | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 14 | `ed34bdeb7e` | 2026-12-07 | 2.06 | 1.44 | 0.15 | +1.0% | -18.2% | 관망 +0.0% / 보유 +0.2% (0일) | 관망 | 진입: ma_cross_up(fast=7, slow=140, kind=ema) AND donchian_break(n=16) AND low_volatility(n=34, q=0.48) | 청산: price_below_ma(n=16, kind=sma) OR ma_cross_down(fast=6, slow=131, kind=sma) | 손절 22.2% / 익절 25.4% / 트레일링 30.2% |
| 15 | `2439726ead` | 2026-10-08 | 1.74 | 1.72 | -0.11 | -5.5% | -23.7% | -5.9% / 보유 -44.6% (60일) | 관망 | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 16 | `88b03c3bd9` | 2026-10-09 | 1.83 | 1.28 | -0.36 | -2.9% | -23.4% | -1.2% / 보유 -43.3% (59일) | 관망 | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 17 | `4f7cd897f0` | 2026-10-10 | 2.23 | 1.32 | -0.03 | -1.7% | -23.9% | -5.5% / 보유 -43.0% (58일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 18 | `f299ac1fca` | 2026-12-05 | 2.05 | 1.37 | -0.47 | -6.3% | -15.1% | 관망 +0.0% / 보유 -2.9% (2일) | 관망 | 진입: volume_spike(n=32, mult=3.479) AND donchian_break(n=27) | 청산: ma_cross_down(fast=4, slow=136, kind=sma) OR ma_cross_down(fast=48, slow=182, kind=sma) | 익절 40.2% / 트레일링 22.6% |
| 19 | `fd1c453679` | 2026-10-10 | 2.02 | 1.63 | 0.09 | -0.3% | -23.3% | -6.6% / 보유 -42.7% (58일) | 관망 | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 20 | `d7fb6c9904` | 2026-10-11 | 1.96 | 1.59 | -0.23 | -8.0% | -25.6% | -6.4% / 보유 -43.2% (57일) | 관망 | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 21 | `b12dd3fbc7` | 2026-10-09 | 1.75 | 1.39 | 0.19 | -0.7% | -30.1% | -2.9% / 보유 -43.7% (60일) | 관망 | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 22 | `6335aeebf2` | 2026-10-10 | 1.99 | 1.45 | -0.09 | -3.4% | -23.9% | -5.5% / 보유 -43.1% (58일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 23 | `c7218973fe` | 2026-12-05 | 1.86 | 1.40 | 0.66 | +10.1% | -13.0% | 관망 +0.0% / 보유 -2.9% (2일) | 관망 | 진입: volume_spike(n=32, mult=3.479) AND donchian_break(n=27) AND low_volatility(n=40, q=0.57) | 청산: ma_cross_down(fast=4, slow=136, kind=sma) | 손절 9.5% / 익절 40.2% / 트레일링 22.6% |
| 24 | `030e70f004` | 2026-10-10 | 1.94 | 1.29 | -0.57 | -10.3% | -20.9% | -4.2% / 보유 -43.1% (58일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 25 | `ed518e2f80` | 2026-10-11 | 2.02 | 1.29 | -0.12 | -5.4% | -22.1% | -5.8% / 보유 -43.2% (57일) | 관망 | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 26 | `84fcd77045` | 2026-10-12 | 1.41 | 1.65 | 0.20 | +1.8% | -12.2% | -3.9% / 보유 -43.3% (56일) | 관망 | 진입: volume_spike(n=15, mult=3.069) AND momentum_pos(n=17, th=0.01) AND volume_spike(n=10, mult=2.61) | 청산: bars_held(n=12) OR ma_cross_down(fast=6, slow=109, kind=sma) | 손절 28.0% / 익절 29.1% / 트레일링 28.7% |
| 27 | `fe1694ce75` | 2026-12-06 | 1.44 | 1.67 | 0.10 | +0.4% | -23.5% | 관망 +0.0% / 보유 +11.0% (2일) | 관망 | 진입: volume_spike(n=58, mult=2.14) AND momentum_pos(n=70, th=0.061) AND macd_pos(f=20, s=36, sig=8) | 청산: bars_held(n=20) |
| 28 | `145603ab9d` | 2026-12-07 | 1.83 | 1.28 | 0.52 | +9.1% | -24.0% | 관망 +0.0% / 보유 +0.2% (0일) | 관망 | 진입: ma_cross_up(fast=4, slow=167, kind=ema) AND donchian_break(n=16) AND low_volatility(n=46, q=0.54) | 청산: price_below_ma(n=53, kind=sma) | 익절 25.2% |
| 29 | `fb64f4b71c` | 2026-12-02 | 1.68 | 1.31 | -0.11 | -5.0% | -29.1% | 관망 +0.0% / 보유 -16.6% (6일) | 관망 | 진입: ma_cross_up(fast=44, slow=191, kind=sma) AND macd_pos(f=13, s=23, sig=12) | 청산: donchian_low_break(n=32) OR donchian_low_break(n=14) | 익절 40.1% |
| 30 | `dbcccb309a` | 2026-12-05 | 1.92 | 1.05 | -0.08 | -4.9% | -28.2% | 관망 +0.0% / 보유 -2.9% (2일) | 관망 | 진입: low_volatility(n=23, q=0.67) AND ma_cross_up(fast=36, slow=140, kind=ema) AND price_above_ma(n=50, kind=sma) | 청산: price_below_ma(n=57, kind=ema) | 익절 44.4% |
| 31 | `08a39b7267` | 2026-10-10 | 1.88 | 1.37 | -0.30 | -6.9% | -21.2% | -6.9% / 보유 -42.7% (58일) | 관망 | 진입: macd_pos(f=14, s=21, sig=7) AND volume_spike(n=29, mult=3.51) | 청산: price_below_ma(n=51, kind=sma) | 익절 60.8% |
| 32 | `39501adda5` | 2026-12-02 | 1.46 | 1.43 | -0.40 | -8.1% | -21.8% | 관망 +0.0% / 보유 -16.6% (6일) | 관망 | 진입: volume_spike(n=17, mult=3.445) AND macd_pos(f=16, s=85, sig=10) AND momentum_pos(n=12, th=0.027) | 청산: rsi_above(n=24, th=84) OR ma_cross_down(fast=28, slow=229, kind=sma) | 익절 31.6% |
| 33 | `64a7ace208` | 2026-12-04 | 1.54 | 1.29 | -0.38 | -7.2% | -19.9% | 관망 +0.0% / 보유 -10.9% (4일) | 관망 | 진입: donchian_break(n=13) AND volume_spike(n=48, mult=3.72) AND ma_cross_up(fast=30, slow=164, kind=sma) | 청산: donchian_low_break(n=43) | 익절 47.0% |
| 34 | `079110d0f5` | 2026-12-01 | 1.36 | 1.41 | -0.48 | -16.2% | -32.7% | -0.7% / 보유 -13.4% (6일) | 관망 | 진입: macd_pos(f=10, s=30, sig=8) AND volume_spike(n=10, mult=1.83) | 청산: donchian_low_break(n=7) | 손절 13.8% / 익절 40.6% |
| 35 | `2ff537b099` | 2026-12-07 | 1.46 | 1.27 | -0.57 | -5.0% | -9.7% | 관망 +0.0% / 보유 +0.2% (0일) | 관망 | 진입: momentum_pos(n=80, th=0.1) AND donchian_break(n=50) | 청산: price_below_ma(n=97, kind=sma) OR bars_held(n=4) | 익절 37.7% |
| 36 | `c6c489d1c0` | 2026-12-04 | 1.38 | 1.26 | 0.38 | +6.7% | -20.0% | 관망 +0.0% / 보유 -10.9% (4일) | 관망 | 진입: low_volatility(n=48, q=0.27) AND ma_cross_up(fast=7, slow=97, kind=ema) AND price_above_ma(n=142, kind=sma) | 청산: price_below_ma(n=127, kind=ema) | 익절 36.3% |
| 37 | `a17efc364e` | 2026-12-06 | 1.43 | 1.19 | -0.09 | -4.7% | -19.5% | 관망 +0.0% / 보유 +11.0% (2일) | 관망 | 진입: volume_spike(n=10, mult=2.004) AND price_above_ma(n=174, kind=sma) AND macd_pos(f=6, s=44, sig=19) | 청산: bars_held(n=45) OR bars_held(n=17) | 손절 24.2% / 익절 21.6% / 트레일링 27.6% |
| 38 | `bda2fb91cb` | 2026-12-02 | 1.26 | 1.30 | -0.28 | -11.5% | -31.5% | 관망 +0.0% / 보유 -16.6% (6일) | 관망 | 진입: volume_spike(n=23, mult=3.18) AND macd_pos(f=5, s=23, sig=5) | 청산: bars_held(n=38) | 익절 32.3% / 트레일링 23.6% |
| 39 | `351f04fb79` | 2026-12-04 | 1.35 | 1.09 | -0.23 | -6.6% | -26.1% | 관망 +0.0% / 보유 -10.9% (4일) | 관망 | 진입: price_above_ma(n=139, kind=ema) AND donchian_break(n=37) | 청산: ma_cross_down(fast=42, slow=128, kind=ema) | 트레일링 8.9% |
| 40 | `20158f4a24` | 2026-11-25 | 1.81 | 1.20 | 0.24 | +3.1% | -23.7% | 관망 +0.0% / 보유 -15.0% (12일) | 관망 | 진입: ma_cross_up(fast=38, slow=104, kind=ema) AND macd_pos(f=12, s=23, sig=10) AND rsi_below(n=2, th=40) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=11, th=88) OR bars_held(n=56) | 익절 27.1% |
| 41 | `007ab9af27` | 2026-11-27 | 1.63 | 1.37 | -0.35 | -7.2% | -25.9% | 관망 +0.0% / 보유 -17.7% (10일) | 관망 | 진입: low_volatility(n=13, q=0.6) AND donchian_break(n=27) | 청산: price_below_ma(n=26, kind=ema) |
| 42 | `2a3b6ffe45` | 2026-11-28 | 1.65 | 1.34 | 0.06 | +0.9% | -16.0% | 관망 +0.0% / 보유 -15.6% (9일) | 관망 | 진입: volume_spike(n=36, mult=3.5) AND macd_pos(f=19, s=57, sig=7) AND ma_cross_up(fast=15, slow=126, kind=sma) | 청산: price_below_ma(n=49, kind=ema) | 손절 8.8% / 트레일링 13.2% |
| 43 | `75d3042712` | 2026-11-29 | 1.82 | 1.18 | -0.12 | -3.5% | -23.4% | -2.7% / 보유 -15.0% (8일) | 관망 | 진입: volume_spike(n=18, mult=2.992) AND low_volatility(n=23, q=0.58) | 청산: price_below_ma(n=62, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.2% |
| 44 | `a9ef9ad230` | 2026-11-27 | 1.43 | 1.49 | 0.50 | +6.0% | -17.7% | 관망 +0.0% / 보유 -16.0% (10일) | 관망 | 진입: momentum_pos(n=105, th=0.017) AND macd_pos(f=9, s=56, sig=9) AND volume_spike(n=14, mult=1.46) | 청산: bars_held(n=13) | 익절 39.7% |
| 45 | `1a5f27d818` | 2026-11-29 | 1.54 | 1.31 | 0.85 | +11.7% | -14.1% | 관망 +0.0% / 보유 -15.0% (8일) | 관망 | 진입: donchian_break(n=60) AND volume_spike(n=47, mult=3.76) | 청산: price_below_ma(n=132, kind=ema) | 손절 4.2% / 익절 37.4% / 트레일링 19.8% |

비교 기준(단순 보유) 샤프 — 학습 1.02 · 검증 0.56 · 시험 -1.33

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.