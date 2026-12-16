# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2026-12-17** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합), 하루 이상 떨어진 별개 기회 3번 이상 · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `20fa805145` | ✅ 70일 | ⬜ +15% 중 0% | ⬜ -3.5% | ✅ 10회 / 기회 3번 | ✅ +45.5%p | ✅ -6% | ✅ 통과 | 5/7 |
| `cdcac84052` | ✅ 69일 | ⬜ +15% 중 0% | ⬜ -4.8% | ✅ 18회 / 기회 4번 | ✅ +43.2%p | ✅ -7% | ✅ 통과 | 5/7 |
| `7ba6000391` | ✅ 69일 | ⬜ +15% 중 0% | ⬜ -2.5% | ✅ 13회 / 기회 5번 | ✅ +45.2%p | ✅ -9% | ✅ 통과 | 5/7 |
| `cba03c6a1a` | ✅ 69일 | ⬜ +15% 중 0% | ⬜ -4.8% | ✅ 12회 / 기회 4번 | ✅ +42.9%p | ✅ -9% | ✅ 통과 | 5/7 |
| `fd1c453679` | ✅ 68일 | ⬜ +15% 중 0% | ⬜ -6.6% | ✅ 14회 / 기회 4번 | ✅ +40.5%p | ✅ -9% | ✅ 통과 | 5/7 |
| `d7fb6c9904` | ✅ 67일 | ⬜ +15% 중 0% | ⬜ -7.3% | ✅ 16회 / 기회 6번 | ✅ +40.3%p | ✅ -11% | ✅ 통과 | 5/7 |
| `4ca2bafdac` | ⬜ 51일 | ✅ +15% 중 49% | ✅ +2.8% | ⬜ 16회 / 기회 1번 | ✅ +45.6%p | ✅ -6% | ✅ 통과 | 5/7 |
| `f7e00c6fe8` | ✅ 70일 | ⬜ +15% 중 0% | ⬜ +0.0% | ⬜ 0회 / 기회 0번 | ✅ +49.0%p | ✅ 0% | ✅ 통과 | 4/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **없음 (모든 전략 관망 중)**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-12-16 16:00 UTC
- 579세대 진화, 전략 35,261개 평가
- 682세대 진화, 전략 67,079개 평가
- 튼튼함 심사: 11개 시도 → 1개 통과 (탈락 사유: 비용3배 5, 이웃파라미터 2, 코인일관성 6)
- 새로 명예의 전당 입성: 1개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.68)
- 퇴출: 08a39b7267

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.74 | 0.75 | +10.3% | -22.0% | 관망 +0.0% / 보유 -49.0% (70일) | 관망 | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `f00b4a37e3` | 2026-10-08 | 2.13 | 1.54 | 0.37 | +5.0% | -29.2% | 관망 +0.0% / 보유 -49.0% (70일) | 관망 | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 3 | `4ca2bafdac` | 2026-10-27 | 1.56 | 2.39 | 0.56 | +9.2% | -17.4% | +2.8% / 보유 -42.7% (51일) | 관망 | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 4 | `7ba6000391` | 2026-10-09 | 1.78 | 2.13 | 0.30 | +4.5% | -17.0% | -2.5% / 보유 -47.7% (69일) | 관망 | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 5 | `3e0a3dbb31` | 2026-10-11 | 2.01 | 2.05 | 0.11 | -0.4% | -16.1% | -4.6% / 보유 -47.6% (67일) | 관망 | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 6 | `20fa805145` | 2026-10-08 | 1.87 | 1.82 | 0.28 | +3.6% | -18.9% | -3.5% / 보유 -49.0% (70일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 7 | `ae82267119` | 2026-10-09 | 1.93 | 1.57 | 0.30 | +3.6% | -16.3% | 관망 +0.0% / 보유 -47.1% (69일) | 관망 | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 8 | `6f3685817a` | 2026-10-10 | 1.88 | 1.42 | 0.11 | -0.6% | -16.9% | 관망 +0.0% / 보유 -47.4% (67일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 9 | `2439726ead` | 2026-10-08 | 1.70 | 2.01 | -0.09 | -5.0% | -23.3% | -5.9% / 보유 -48.8% (70일) | 관망 | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 10 | `114ad67d25` | 2026-10-11 | 2.03 | 1.72 | -0.02 | -3.3% | -27.4% | -5.1% / 보유 -47.6% (67일) | 관망 | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 11 | `cba03c6a1a` | 2026-10-09 | 1.72 | 1.98 | 0.19 | +2.1% | -19.4% | -4.8% / 보유 -47.7% (69일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 12 | `5ade91c3ae` | 2026-10-13 | 1.70 | 1.56 | 0.60 | +7.5% | -10.4% | 관망 +0.0% / 보유 -46.8% (65일) | 관망 | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 13 | `cdcac84052` | 2026-10-09 | 1.79 | 1.70 | 0.10 | +2.8% | -21.9% | -4.8% / 보유 -48.0% (69일) | 관망 | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 14 | `6335aeebf2` | 2026-10-10 | 1.96 | 1.62 | -0.15 | -4.4% | -23.9% | -5.5% / 보유 -47.4% (67일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 15 | `88b03c3bd9` | 2026-10-09 | 1.83 | 1.26 | -0.38 | -3.2% | -23.4% | -1.2% / 보유 -47.7% (69일) | 관망 | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 16 | `c18a1bd000` | 2026-12-15 | 2.06 | 1.31 | 0.04 | -2.5% | -26.4% | 관망 +0.0% / 보유 -0.7% (2일) | 관망 | 진입: macd_pos(f=12, s=35, sig=14) AND low_volatility(n=21, q=0.69) AND momentum_pos(n=38, th=0.002) | 청산: donchian_low_break(n=7) OR rsi_above(n=27, th=84) OR bars_held(n=52) | 익절 26.4% |
| 17 | `ed518e2f80` | 2026-10-11 | 2.02 | 1.48 | -0.12 | -5.4% | -22.1% | -5.8% / 보유 -47.6% (67일) | 관망 | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 18 | `d7fb6c9904` | 2026-10-11 | 1.93 | 1.71 | -0.27 | -8.7% | -25.6% | -7.3% / 보유 -47.6% (67일) | 관망 | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 19 | `b12dd3fbc7` | 2026-10-09 | 1.74 | 1.41 | 0.19 | +0.1% | -30.1% | -2.9% / 보유 -48.0% (69일) | 관망 | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 20 | `4f7cd897f0` | 2026-10-10 | 2.16 | 1.28 | -0.03 | -1.7% | -23.9% | -5.5% / 보유 -47.4% (68일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 21 | `86c5140603` | 2026-12-13 | 1.76 | 1.55 | -0.80 | -15.8% | -29.3% | 관망 +0.0% / 보유 -5.6% (4일) | 관망 | 진입: ma_cross_up(fast=44, slow=196, kind=sma) AND donchian_break(n=12) | 청산: bars_held(n=20) | 익절 31.8% / 트레일링 29.2% |
| 22 | `fd1c453679` | 2026-10-10 | 1.96 | 1.62 | 0.09 | -0.3% | -23.3% | -6.6% / 보유 -47.1% (68일) | 관망 | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 23 | `030e70f004` | 2026-10-10 | 1.91 | 1.34 | -0.57 | -10.3% | -20.9% | -4.2% / 보유 -47.4% (67일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 24 | `f33da6fd81` 🆕 | 2026-12-17 | 1.69 | 1.54 | 0.61 | +6.6% | -14.0% | - | - | 진입: volume_spike(n=38, mult=2.72) AND price_above_ma(n=230, kind=sma) AND price_above_ma(n=26, kind=ema) | 청산: price_below_ma(n=21, kind=ema) OR rsi_above(n=25, th=79) | 익절 26.6% / 트레일링 27.9% |
| 25 | `4ec3a69b6f` | 2026-12-17 | 1.75 | 1.45 | -0.21 | -2.9% | -13.0% | 관망 +0.0% / 보유 -0.9% (0일) | 관망 | 진입: donchian_break(n=98) AND volume_spike(n=40, mult=3.2) AND ma_cross_up(fast=31, slow=190, kind=sma) | 청산: bars_held(n=49) OR price_below_ma(n=136, kind=ema) | 익절 18.6% |
| 26 | `50a2bab84e` | 2026-12-15 | 1.70 | 1.50 | 0.71 | +9.7% | -15.0% | 관망 +0.0% / 보유 -0.7% (2일) | 관망 | 진입: macd_pos(f=12, s=35, sig=14) AND price_above_ma(n=227, kind=sma) AND low_volatility(n=60, q=0.21) | 청산: donchian_low_break(n=7) OR rsi_above(n=27, th=84) OR bars_held(n=52) | 익절 26.4% |
| 27 | `d1ff7a9085` | 2026-12-17 | 1.44 | 1.73 | 0.53 | +5.3% | -12.3% | 관망 +0.0% / 보유 -0.9% (0일) | 관망 | 진입: volume_spike(n=49, mult=3.71) AND low_volatility(n=54, q=0.43) AND macd_pos(f=16, s=43, sig=11) | 청산: price_below_ma(n=91, kind=sma) | 손절 4.5% / 익절 12.9% |
| 28 | `276b7973d6` | 2026-12-12 | 1.39 | 1.67 | 0.78 | +12.8% | -16.3% | 관망 +0.0% / 보유 -5.3% (5일) | 관망 | 진입: donchian_break(n=37) AND volume_spike(n=59, mult=2.4) AND macd_pos(f=19, s=45, sig=13) | 청산: price_below_ma(n=67, kind=sma) OR rsi_above(n=30, th=86) | 손절 3.5% / 익절 47.7% |
| 29 | `dfd73f7b1a` | 2026-12-10 | 1.32 | 1.71 | 0.28 | +3.8% | -23.8% | 관망 +0.0% / 보유 -10.1% (7일) | 관망 | 진입: donchian_break(n=14) AND volume_spike(n=55, mult=2.9) | 청산: bars_held(n=55) OR bars_held(n=39) | 손절 18.1% / 트레일링 11.9% |
| 30 | `7a282a4d60` | 2026-12-11 | 1.40 | 1.63 | -0.20 | -4.1% | -13.3% | 관망 +0.0% / 보유 -6.4% (6일) | 관망 | 진입: volume_spike(n=29, mult=3.36) AND donchian_break(n=35) | 청산: ma_cross_down(fast=31, slow=145, kind=sma) OR bars_held(n=59) | 손절 5.4% |
| 31 | `c3648bb454` | 2026-12-11 | 1.42 | 1.60 | 0.67 | +11.7% | -17.7% | 관망 +0.0% / 보유 -6.4% (6일) | 관망 | 진입: macd_pos(f=15, s=47, sig=14) AND macd_pos(f=5, s=21, sig=5) AND volume_spike(n=17, mult=2.53) | 청산: price_below_ma(n=57, kind=sma) OR price_below_ma(n=20, kind=sma) | 익절 13.2% |
| 32 | `5cf7dee5d5` | 2026-12-15 | 1.62 | 1.29 | -0.42 | -15.5% | -34.0% | 관망 +0.0% / 보유 -0.7% (2일) | 관망 | 진입: macd_pos(f=7, s=35, sig=9) AND volume_spike(n=25, mult=1.85) | 청산: donchian_low_break(n=23) | 손절 3.2% / 트레일링 14.5% |
| 33 | `7dde05d388` | 2026-12-11 | 1.61 | 1.27 | 0.35 | +2.8% | -17.4% | 관망 +0.0% / 보유 -6.4% (6일) | 관망 | 진입: price_above_ma(n=112, kind=ema) AND volume_spike(n=16, mult=3.22) AND macd_pos(f=14, s=46, sig=12) | 청산: price_below_ma(n=19, kind=ema) | 익절 20.9% |
| 34 | `17ca69cf13` | 2026-12-16 | 1.77 | 1.11 | 0.28 | +3.8% | -21.6% | 관망 +0.0% / 보유 -0.4% (1일) | 관망 | 진입: volume_spike(n=45, mult=2.7) AND donchian_break(n=51) AND macd_pos(f=6, s=50, sig=12) | 청산: bars_held(n=40) | 손절 19.8% / 익절 11.8% |
| 35 | `dc82dbf58b` | 2026-12-13 | 1.46 | 1.34 | 0.55 | +5.2% | -13.9% | 관망 +0.0% / 보유 -5.6% (4일) | 관망 | 진입: macd_pos(f=10, s=46, sig=12) AND ma_cross_up(fast=35, slow=151, kind=sma) AND volume_spike(n=18, mult=2.35) | 청산: ma_cross_down(fast=20, slow=23, kind=ema) OR price_below_ma(n=21, kind=sma) | 익절 28.2% / 트레일링 26.9% |
| 36 | `f1db249b47` | 2026-12-14 | 1.37 | 1.44 | -0.22 | -2.8% | -17.8% | 관망 +0.0% / 보유 -5.1% (3일) | 관망 | 진입: volume_spike(n=47, mult=3.86) AND ma_cross_up(fast=46, slow=164, kind=ema) | 청산: donchian_low_break(n=44) OR ma_cross_down(fast=36, slow=85, kind=sma) | 익절 36.7% |
| 37 | `3f295657fe` | 2026-12-14 | 1.50 | 1.28 | -0.00 | -2.1% | -20.9% | 관망 +0.0% / 보유 -5.1% (3일) | 관망 | 진입: macd_pos(f=8, s=37, sig=13) AND low_volatility(n=29, q=0.25) AND price_above_ma(n=93, kind=sma) | 청산: price_below_ma(n=40, kind=ema) | 익절 49.0% / 트레일링 13.3% |
| 38 | `b78c3c153d` | 2026-12-14 | 1.31 | 1.47 | 0.36 | +4.4% | -20.9% | 관망 +0.0% / 보유 -5.1% (3일) | 관망 | 진입: volume_spike(n=32, mult=3.34) AND low_volatility(n=56, q=0.46) AND price_above_ma(n=28, kind=sma) | 청산: ma_cross_down(fast=16, slow=28, kind=ema) | 익절 37.4% |
| 39 | `ddc5086e89` | 2026-12-12 | 1.39 | 1.37 | -0.09 | -2.9% | -23.1% | 관망 +0.0% / 보유 -5.3% (5일) | 관망 | 진입: macd_pos(f=7, s=45, sig=5) AND momentum_pos(n=96, th=0.054) | 청산: bars_held(n=18) | 손절 3.9% / 익절 45.1% / 트레일링 13.9% |
| 40 | `7a86b08796` | 2026-12-13 | 1.62 | 1.12 | 0.40 | +7.2% | -19.9% | 관망 +0.0% / 보유 -5.6% (4일) | 관망 | 진입: low_volatility(n=37, q=0.24) AND donchian_break(n=30) | 청산: price_below_ma(n=131, kind=ema) |
| 41 | `20f7c5ceae` | 2026-12-10 | 1.25 | 1.44 | 0.08 | -0.0% | -11.9% | 관망 +0.0% / 보유 -10.1% (7일) | 관망 | 진입: volume_spike(n=32, mult=3.479) AND donchian_break(n=27) | 청산: price_below_ma(n=16, kind=sma) OR ma_cross_down(fast=5, slow=131, kind=sma) | 익절 40.2% / 트레일링 22.6% |
| 42 | `e906b49afe` | 2026-12-16 | 1.40 | 1.25 | 0.24 | -0.1% | -23.3% | 관망 +0.0% / 보유 -0.4% (1일) | 관망 | 진입: volume_spike(n=47, mult=3.03) AND macd_pos(f=15, s=52, sig=11) | 청산: bars_held(n=18) OR ma_cross_down(fast=48, slow=104, kind=ema) | 트레일링 13.9% |
| 43 | `6300f3dd58` | 2026-12-16 | 1.43 | 1.17 | -0.12 | -3.8% | -21.7% | 관망 +0.0% / 보유 -0.4% (1일) | 관망 | 진입: ma_cross_up(fast=48, slow=29, kind=sma) AND volume_spike(n=47, mult=3.52) | 청산: bars_held(n=50) OR price_below_ma(n=105, kind=sma) | 익절 10.2% |
| 44 | `899df3a480` | 2026-12-10 | 1.26 | 1.31 | 0.78 | +9.5% | -10.5% | 관망 +0.0% / 보유 -10.1% (7일) | 관망 | 진입: macd_pos(f=10, s=52, sig=10) AND low_volatility(n=52, q=0.32) AND donchian_break(n=50) | 청산: price_below_ma(n=16, kind=sma) |
| 45 | `4c48a6841f` | 2026-12-12 | 1.17 | 1.29 | -0.41 | -5.2% | -17.6% | 관망 +0.0% / 보유 -5.3% (5일) | 관망 | 진입: momentum_pos(n=99, th=0.173) AND donchian_break(n=76) | 청산: bars_held(n=44) | 트레일링 19.9% |

비교 기준(단순 보유) 샤프 — 학습 0.96 · 검증 0.68 · 시험 -1.50

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.