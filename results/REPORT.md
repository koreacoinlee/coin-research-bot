# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2026-12-16** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합), 하루 이상 떨어진 별개 기회 3번 이상 · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `20fa805145` | ✅ 70일 | ⬜ +15% 중 0% | ⬜ -3.5% | ✅ 10회 / 기회 3번 | ✅ +45.3%p | ✅ -6% | ✅ 통과 | 5/7 |
| `cdcac84052` | ✅ 68일 | ⬜ +15% 중 0% | ⬜ -4.8% | ✅ 18회 / 기회 4번 | ✅ +43.0%p | ✅ -7% | ✅ 통과 | 5/7 |
| `7ba6000391` | ✅ 68일 | ⬜ +15% 중 0% | ⬜ -2.5% | ✅ 13회 / 기회 5번 | ✅ +45.0%p | ✅ -9% | ✅ 통과 | 5/7 |
| `cba03c6a1a` | ✅ 68일 | ⬜ +15% 중 0% | ⬜ -4.8% | ✅ 12회 / 기회 4번 | ✅ +42.7%p | ✅ -9% | ✅ 통과 | 5/7 |
| `fd1c453679` | ✅ 67일 | ⬜ +15% 중 0% | ⬜ -6.6% | ✅ 14회 / 기회 4번 | ✅ +40.2%p | ✅ -9% | ✅ 통과 | 5/7 |
| `08a39b7267` | ✅ 67일 | ⬜ +15% 중 0% | ⬜ -6.9% | ✅ 10회 / 기회 3번 | ✅ +39.9%p | ✅ -11% | ✅ 통과 | 5/7 |
| `d7fb6c9904` | ✅ 66일 | ⬜ +15% 중 0% | ⬜ -7.3% | ✅ 16회 / 기회 6번 | ✅ +40.1%p | ✅ -11% | ✅ 통과 | 5/7 |
| `4ca2bafdac` | ⬜ 50일 | ✅ +15% 중 49% | ✅ +2.8% | ⬜ 16회 / 기회 1번 | ✅ +45.3%p | ✅ -6% | ✅ 통과 | 5/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **없음 (모든 전략 관망 중)**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-12-15 20:00 UTC
- 787세대 진화, 전략 46,855개 평가
- 817세대 진화, 전략 92,827개 평가
- 튼튼함 심사: 19개 시도 → 3개 통과 (탈락 사유: 코인일관성 12, 이웃파라미터 5, 비용3배 10)
- 새로 명예의 전당 입성: 3개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.63)
- 퇴출: b33e015295, 7eb5908e56, 7b97f3493d

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.74 | 0.75 | +10.3% | -22.0% | 관망 +0.0% / 보유 -48.8% (70일) | 관망 | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `f00b4a37e3` | 2026-10-08 | 2.12 | 1.54 | 0.37 | +5.0% | -29.2% | 관망 +0.0% / 보유 -48.8% (70일) | 관망 | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 3 | `4ca2bafdac` | 2026-10-27 | 1.55 | 2.43 | 0.56 | +9.2% | -17.4% | +2.8% / 보유 -42.5% (50일) | 관망 | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 4 | `7ba6000391` | 2026-10-09 | 1.78 | 2.13 | 0.34 | +5.4% | -17.0% | -2.5% / 보유 -47.5% (68일) | 관망 | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 5 | `3e0a3dbb31` | 2026-10-11 | 2.01 | 2.05 | 0.11 | -0.4% | -16.1% | -4.6% / 보유 -47.4% (66일) | 관망 | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 6 | `20fa805145` | 2026-10-08 | 1.86 | 1.82 | 0.28 | +3.6% | -18.9% | -3.5% / 보유 -48.8% (70일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 7 | `ae82267119` | 2026-10-09 | 1.92 | 1.59 | 0.30 | +3.6% | -16.3% | 관망 +0.0% / 보유 -46.9% (68일) | 관망 | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 8 | `6f3685817a` | 2026-10-10 | 1.86 | 1.42 | 0.11 | -0.6% | -16.9% | 관망 +0.0% / 보유 -47.2% (66일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 9 | `cba03c6a1a` | 2026-10-09 | 1.71 | 2.02 | 0.19 | +2.1% | -19.4% | -4.8% / 보유 -47.5% (68일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 10 | `2439726ead` | 2026-10-08 | 1.69 | 2.01 | -0.09 | -5.0% | -23.3% | -5.9% / 보유 -48.6% (69일) | 관망 | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 11 | `114ad67d25` | 2026-10-11 | 2.02 | 1.72 | -0.02 | -3.3% | -27.4% | -5.1% / 보유 -47.4% (66일) | 관망 | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 12 | `5ade91c3ae` | 2026-10-13 | 1.70 | 1.56 | 0.60 | +7.5% | -10.4% | 관망 +0.0% / 보유 -46.6% (64일) | 관망 | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 13 | `cdcac84052` | 2026-10-09 | 1.78 | 1.74 | 0.10 | +2.8% | -21.9% | -4.8% / 보유 -47.8% (68일) | 관망 | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 14 | `6335aeebf2` | 2026-10-10 | 1.95 | 1.62 | -0.15 | -4.4% | -23.9% | -5.5% / 보유 -47.2% (66일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 15 | `88b03c3bd9` | 2026-10-09 | 1.83 | 1.24 | -0.34 | -2.3% | -23.4% | -1.2% / 보유 -47.5% (68일) | 관망 | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 16 | `c18a1bd000` | 2026-12-15 | 2.06 | 1.31 | 0.04 | -2.5% | -26.4% | 관망 +0.0% / 보유 -0.2% (1일) | 관망 | 진입: macd_pos(f=12, s=35, sig=14) AND low_volatility(n=21, q=0.69) AND momentum_pos(n=38, th=0.002) | 청산: donchian_low_break(n=7) OR rsi_above(n=27, th=84) OR bars_held(n=52) | 익절 26.4% |
| 17 | `ed518e2f80` | 2026-10-11 | 2.01 | 1.48 | -0.12 | -5.4% | -22.1% | -5.8% / 보유 -47.4% (66일) | 관망 | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 18 | `4f7cd897f0` | 2026-10-10 | 2.15 | 1.32 | -0.03 | -1.7% | -23.9% | -5.5% / 보유 -47.2% (67일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 19 | `d7fb6c9904` | 2026-10-11 | 1.92 | 1.71 | -0.27 | -8.7% | -25.6% | -7.3% / 보유 -47.4% (66일) | 관망 | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 20 | `b12dd3fbc7` | 2026-10-09 | 1.74 | 1.41 | 0.19 | +0.1% | -30.1% | -2.9% / 보유 -47.8% (68일) | 관망 | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 21 | `fd1c453679` | 2026-10-10 | 1.96 | 1.65 | 0.09 | -0.3% | -23.3% | -6.6% / 보유 -46.9% (67일) | 관망 | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 22 | `86c5140603` | 2026-12-13 | 1.76 | 1.54 | -0.75 | -15.3% | -29.3% | 관망 +0.0% / 보유 -5.2% (3일) | 관망 | 진입: ma_cross_up(fast=44, slow=196, kind=sma) AND donchian_break(n=12) | 청산: bars_held(n=20) | 익절 31.8% / 트레일링 29.2% |
| 23 | `030e70f004` | 2026-10-10 | 1.89 | 1.34 | -0.57 | -10.3% | -20.9% | -4.2% / 보유 -47.2% (66일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 24 | `50a2bab84e` | 2026-12-15 | 1.70 | 1.50 | 0.71 | +9.7% | -15.0% | 관망 +0.0% / 보유 -0.2% (1일) | 관망 | 진입: macd_pos(f=12, s=35, sig=14) AND price_above_ma(n=227, kind=sma) AND low_volatility(n=60, q=0.21) | 청산: donchian_low_break(n=7) OR rsi_above(n=27, th=84) OR bars_held(n=52) | 익절 26.4% |
| 25 | `08a39b7267` | 2026-10-10 | 1.86 | 1.54 | -0.30 | -6.8% | -21.2% | -6.9% / 보유 -46.9% (67일) | 관망 | 진입: macd_pos(f=14, s=21, sig=7) AND volume_spike(n=29, mult=3.51) | 청산: price_below_ma(n=51, kind=sma) | 익절 60.8% |
| 26 | `276b7973d6` | 2026-12-12 | 1.39 | 1.67 | 0.78 | +12.8% | -16.3% | 관망 +0.0% / 보유 -5.0% (4일) | 관망 | 진입: donchian_break(n=37) AND volume_spike(n=59, mult=2.4) AND macd_pos(f=19, s=45, sig=13) | 청산: price_below_ma(n=67, kind=sma) OR rsi_above(n=30, th=86) | 손절 3.5% / 익절 47.7% |
| 27 | `dfd73f7b1a` | 2026-12-10 | 1.32 | 1.71 | 0.28 | +3.8% | -23.8% | 관망 +0.0% / 보유 -9.7% (6일) | 관망 | 진입: donchian_break(n=14) AND volume_spike(n=55, mult=2.9) | 청산: bars_held(n=55) OR bars_held(n=39) | 손절 18.1% / 트레일링 11.9% |
| 28 | `c3648bb454` | 2026-12-11 | 1.42 | 1.60 | 0.68 | +11.7% | -17.7% | 관망 +0.0% / 보유 -6.0% (5일) | 관망 | 진입: macd_pos(f=15, s=47, sig=14) AND macd_pos(f=5, s=21, sig=5) AND volume_spike(n=17, mult=2.53) | 청산: price_below_ma(n=57, kind=sma) OR price_below_ma(n=20, kind=sma) | 익절 13.2% |
| 29 | `84fcd77045` | 2026-10-12 | 1.37 | 1.57 | 0.20 | +1.8% | -12.2% | -3.9% / 보유 -47.5% (65일) | 관망 | 진입: volume_spike(n=15, mult=3.069) AND momentum_pos(n=17, th=0.01) AND volume_spike(n=10, mult=2.61) | 청산: bars_held(n=12) OR ma_cross_down(fast=6, slow=109, kind=sma) | 손절 28.0% / 익절 29.1% / 트레일링 28.7% |
| 30 | `7a282a4d60` | 2026-12-11 | 1.38 | 1.63 | -0.20 | -4.1% | -13.3% | 관망 +0.0% / 보유 -6.0% (5일) | 관망 | 진입: volume_spike(n=29, mult=3.36) AND donchian_break(n=35) | 청산: ma_cross_down(fast=31, slow=145, kind=sma) OR bars_held(n=59) | 손절 5.4% |
| 31 | `17ca69cf13` 🆕 | 2026-12-16 | 1.76 | 1.15 | 0.28 | +3.8% | -21.6% | - | - | 진입: volume_spike(n=45, mult=2.7) AND donchian_break(n=51) AND macd_pos(f=6, s=50, sig=12) | 청산: bars_held(n=40) | 손절 19.8% / 익절 11.8% |
| 32 | `5cf7dee5d5` | 2026-12-15 | 1.61 | 1.29 | -0.39 | -14.8% | -34.0% | 관망 +0.0% / 보유 -0.2% (1일) | 관망 | 진입: macd_pos(f=7, s=35, sig=9) AND volume_spike(n=25, mult=1.85) | 청산: donchian_low_break(n=23) | 손절 3.2% / 트레일링 14.5% |
| 33 | `7dde05d388` | 2026-12-11 | 1.61 | 1.27 | 0.35 | +2.8% | -17.4% | 관망 +0.0% / 보유 -6.0% (5일) | 관망 | 진입: price_above_ma(n=112, kind=ema) AND volume_spike(n=16, mult=3.22) AND macd_pos(f=14, s=46, sig=12) | 청산: price_below_ma(n=19, kind=ema) | 익절 20.9% |
| 34 | `dc82dbf58b` | 2026-12-13 | 1.47 | 1.34 | 0.55 | +5.2% | -13.9% | 관망 +0.0% / 보유 -5.2% (3일) | 관망 | 진입: macd_pos(f=10, s=46, sig=12) AND ma_cross_up(fast=35, slow=151, kind=sma) AND volume_spike(n=18, mult=2.35) | 청산: ma_cross_down(fast=20, slow=23, kind=ema) OR price_below_ma(n=21, kind=sma) | 익절 28.2% / 트레일링 26.9% |
| 35 | `f1db249b47` | 2026-12-14 | 1.36 | 1.44 | -0.22 | -2.9% | -17.8% | 관망 +0.0% / 보유 -4.7% (2일) | 관망 | 진입: volume_spike(n=47, mult=3.86) AND ma_cross_up(fast=46, slow=164, kind=ema) | 청산: donchian_low_break(n=44) OR ma_cross_down(fast=36, slow=85, kind=sma) | 익절 36.7% |
| 36 | `3f295657fe` | 2026-12-14 | 1.50 | 1.28 | 0.04 | -1.1% | -20.9% | 관망 +0.0% / 보유 -4.7% (2일) | 관망 | 진입: macd_pos(f=8, s=37, sig=13) AND low_volatility(n=29, q=0.25) AND price_above_ma(n=93, kind=sma) | 청산: price_below_ma(n=40, kind=ema) | 익절 49.0% / 트레일링 13.3% |
| 37 | `b78c3c153d` | 2026-12-14 | 1.31 | 1.47 | 0.36 | +4.4% | -20.9% | 관망 +0.0% / 보유 -4.7% (2일) | 관망 | 진입: volume_spike(n=32, mult=3.34) AND low_volatility(n=56, q=0.46) AND price_above_ma(n=28, kind=sma) | 청산: ma_cross_down(fast=16, slow=28, kind=ema) | 익절 37.4% |
| 38 | `ddc5086e89` | 2026-12-12 | 1.39 | 1.37 | -0.09 | -2.9% | -23.1% | 관망 +0.0% / 보유 -5.0% (4일) | 관망 | 진입: macd_pos(f=7, s=45, sig=5) AND momentum_pos(n=96, th=0.054) | 청산: bars_held(n=18) | 손절 3.9% / 익절 45.1% / 트레일링 13.9% |
| 39 | `7a86b08796` | 2026-12-13 | 1.61 | 1.12 | 0.40 | +7.2% | -19.9% | 관망 +0.0% / 보유 -5.2% (3일) | 관망 | 진입: low_volatility(n=37, q=0.24) AND donchian_break(n=30) | 청산: price_below_ma(n=131, kind=ema) |
| 40 | `20f7c5ceae` | 2026-12-10 | 1.25 | 1.44 | 0.08 | -0.0% | -11.9% | 관망 +0.0% / 보유 -9.7% (6일) | 관망 | 진입: volume_spike(n=32, mult=3.479) AND donchian_break(n=27) | 청산: price_below_ma(n=16, kind=sma) OR ma_cross_down(fast=5, slow=131, kind=sma) | 익절 40.2% / 트레일링 22.6% |
| 41 | `e906b49afe` 🆕 | 2026-12-16 | 1.40 | 1.25 | 0.24 | -0.1% | -23.3% | - | - | 진입: volume_spike(n=47, mult=3.03) AND macd_pos(f=15, s=52, sig=11) | 청산: bars_held(n=18) OR ma_cross_down(fast=48, slow=104, kind=ema) | 트레일링 13.9% |
| 42 | `6300f3dd58` 🆕 | 2026-12-16 | 1.41 | 1.22 | -0.12 | -3.8% | -21.7% | - | - | 진입: ma_cross_up(fast=48, slow=29, kind=sma) AND volume_spike(n=47, mult=3.52) | 청산: bars_held(n=50) OR price_below_ma(n=105, kind=sma) | 익절 10.2% |
| 43 | `899df3a480` | 2026-12-10 | 1.26 | 1.31 | 0.78 | +9.5% | -10.5% | 관망 +0.0% / 보유 -9.7% (6일) | 관망 | 진입: macd_pos(f=10, s=52, sig=10) AND low_volatility(n=52, q=0.32) AND donchian_break(n=50) | 청산: price_below_ma(n=16, kind=sma) |
| 44 | `4c48a6841f` | 2026-12-12 | 1.16 | 1.29 | -0.35 | -4.3% | -17.6% | 관망 +0.0% / 보유 -5.0% (4일) | 관망 | 진입: momentum_pos(n=99, th=0.173) AND donchian_break(n=76) | 청산: bars_held(n=44) | 트레일링 19.9% |
| 45 | `1af4ac08b4` | 2026-12-06 | 2.28 | 1.42 | 0.11 | -2.1% | -24.5% | 관망 +0.0% / 보유 +2.8% (10일) | 관망 | 진입: volume_spike(n=10, mult=2.004) AND ma_cross_up(fast=32, slow=96, kind=ema) AND macd_pos(f=6, s=46, sig=18) | 청산: bars_held(n=45) OR ma_cross_down(fast=27, slow=92, kind=ema) OR ma_cross_down(fast=11, slow=95, kind=ema) | 손절 24.1% / 익절 21.6% / 트레일링 27.6% |

비교 기준(단순 보유) 샤프 — 학습 0.97 · 검증 0.63 · 시험 -1.45

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.