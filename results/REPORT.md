# 🤖 코인 전략 연구 리포트

마지막 업데이트: **2026-12-26** · 대상: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 봉: 4h

## 🎓 졸업 심사

전당에 오른 뒤 **실제로 새로 쌓인 시세**로 매기는 시험이에요. 기준: 전진 60일 이상 · 그 기간 +10% 넘는 상승장에서 상승폭의 30% 이상을 실제로 벌 것 · 전진 수익 0% 초과 · 실제 거래 10회 이상(4코인 합), 하루 이상 떨어진 별개 기회 3번 이상 · 같은 기간 단순 보유보다 나은 수익 · 코인별 최대 낙폭 -20% 이내 · 튼튼함 심사 통과.

**졸업한 전략: 아직 없음**

졸업에 가장 가까운 전략:

| ID | 전진 기간 | 상승장 참여 | 실제 수익 | 실제 거래 | 보유 대비 | 최대 낙폭 | 튼튼함 | 통과 |
|---|---|---|---|---|---|---|---|---|
| `4ca2bafdac` | ✅ 60일 | ⬜ +15% 중 19% | ✅ +1.9% | ✅ 18회 / 기회 3번 | ✅ +36.9%p | ✅ -6% | ✅ 통과 | 6/7 |
| `20fa805145` | ✅ 79일 | ⬜ +15% 중 0% | ⬜ -4.0% | ✅ 11회 / 기회 4번 | ✅ +38.1%p | ✅ -6% | ✅ 통과 | 5/7 |
| `2439726ead` | ✅ 78일 | ⬜ +15% 중 0% | ⬜ -4.4% | ✅ 10회 / 기회 3번 | ✅ +37.5%p | ✅ -12% | ✅ 통과 | 5/7 |
| `cdcac84052` | ✅ 78일 | ⬜ +15% 중 -3% | ⬜ -5.0% | ✅ 24회 / 기회 6번 | ✅ +36.0%p | ✅ -11% | ✅ 통과 | 5/7 |
| `7ba6000391` | ✅ 77일 | ⬜ +15% 중 -1% | ⬜ -2.0% | ✅ 19회 / 기회 8번 | ✅ +38.7%p | ✅ -11% | ✅ 통과 | 5/7 |
| `cba03c6a1a` | ✅ 77일 | ⬜ +15% 중 0% | ⬜ -5.3% | ✅ 13회 / 기회 5번 | ✅ +35.3%p | ✅ -9% | ✅ 통과 | 5/7 |
| `fd1c453679` | ✅ 77일 | ⬜ +15% 중 9% | ⬜ -6.0% | ✅ 18회 / 기회 5번 | ✅ +33.9%p | ✅ -11% | ✅ 통과 | 5/7 |
| `4f7cd897f0` | ✅ 76일 | ⬜ +15% 중 0% | ⬜ -6.0% | ✅ 10회 / 기회 5번 | ✅ +34.4%p | ✅ -10% | ✅ 통과 | 5/7 |

## 📡 지금 보유 신호

전당 전략 45개 중 현재 코인을 들고 있는 전략: **XRP 8개 · BTC 5개 · ETH 3개 · SOL 3개**

## 오늘
- 데이터: KRW-BTC, KRW-ETH, KRW-XRP, KRW-SOL · 4h · 마지막 봉 2026-12-25 08:00 UTC
- 599세대 진화, 전략 36,919개 평가
- 661세대 진화, 전략 69,454개 평가
- 튼튼함 심사: 17개 시도 → 3개 통과 (탈락 사유: 비용3배 4, 코인일관성 11, 이웃파라미터 9)
- 새로 명예의 전당 입성: 3개 (오늘 누적 3/3, 검증 구간 B&H 샤프 0.78)
- 퇴출: 4ec3a69b6f, f33da6fd81, 4c1c17bfe0

## 명예의 전당

| # | ID | 발견일 | 학습 샤프 | 검증 샤프 | 시험 샤프 | 시험 CAGR | 시험 MDD | 전진 수익 / 같은 기간 보유 | 지금 | 전략 |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | `f7e00c6fe8` | 2026-10-08 | 1.95 | 1.81 | 0.82 | +12.9% | -22.0% | 관망 +0.0% / 보유 -42.1% (79일) | 관망 | 진입: donchian_break(n=71) AND price_above_ma(n=197, kind=sma) | 청산: price_below_ma(n=22, kind=ema) | 손절 19.1% / 익절 27.3% / 트레일링 24.5% |
| 2 | `f00b4a37e3` | 2026-10-08 | 2.13 | 1.61 | 0.21 | +2.6% | -29.2% | 관망 +0.0% / 보유 -42.1% (79일) | 관망 | 진입: donchian_break(n=66) AND price_above_ma(n=197, kind=sma) AND volume_spike(n=44, mult=1.334) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 3 | `7ba6000391` | 2026-10-09 | 1.81 | 2.13 | 0.48 | +7.8% | -17.9% | -2.0% / 보유 -40.7% (77일) | XRP | 진입: donchian_break(n=26) | 청산: price_below_ma(n=15, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.1% / 트레일링 21.4% |
| 4 | `4ca2bafdac` | 2026-10-27 | 1.56 | 2.49 | 0.67 | +12.3% | -17.4% | +1.9% / 보유 -35.0% (60일) | XRP | 진입: donchian_break(n=86) OR drawdown_from_high(n=21, th=0.19) | 청산: donchian_low_break(n=27) OR price_below_ma(n=30, kind=ema) | 익절 6.2% |
| 5 | `3e0a3dbb31` | 2026-10-11 | 2.01 | 1.96 | 0.11 | -0.5% | -16.1% | -5.1% / 보유 -40.5% (76일) | 관망 | 진입: volume_spike(n=26, mult=3.63) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 6 | `ae82267119` | 2026-10-09 | 1.94 | 1.53 | 0.30 | +3.4% | -16.3% | 관망 +0.0% / 보유 -39.9% (78일) | 관망 | 진입: price_above_ma(n=169, kind=ema) AND volume_spike(n=35, mult=3.62) | 청산: price_below_ma(n=56, kind=sma) | 익절 38.6% |
| 7 | `2439726ead` | 2026-10-08 | 1.68 | 1.98 | -0.02 | -3.3% | -21.9% | -4.4% / 보유 -41.9% (78일) | BTC·XRP | 진입: donchian_break(n=12) AND volume_spike(n=24, mult=2.89) | 청산: price_below_ma(n=116, kind=sma) |
| 8 | `20fa805145` | 2026-10-08 | 1.87 | 1.71 | 0.35 | +4.7% | -17.7% | -4.0% / 보유 -42.1% (79일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=37, mult=3.51) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 9 | `6f3685817a` | 2026-10-10 | 1.86 | 1.38 | 0.16 | +0.1% | -16.9% | 관망 +0.0% / 보유 -40.4% (76일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) AND ma_cross_up(fast=13, slow=154, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 30.7% |
| 10 | `cba03c6a1a` | 2026-10-09 | 1.69 | 1.99 | 0.26 | +2.9% | -18.3% | -5.3% / 보유 -40.7% (77일) | 관망 | 진입: macd_pos(f=16, s=21, sig=7) AND volume_spike(n=32, mult=3.51) | 청산: ma_cross_down(fast=8, slow=102, kind=sma) | 익절 27.3% |
| 11 | `b12dd3fbc7` | 2026-10-09 | 1.74 | 1.52 | 0.28 | +3.7% | -30.1% | -2.4% / 보유 -41.0% (78일) | BTC·XRP | 진입: donchian_break(n=52) | 청산: price_below_ma(n=42, kind=sma) OR donchian_low_break(n=53) | 익절 33.6% |
| 12 | `5ade91c3ae` | 2026-10-13 | 1.70 | 1.47 | 0.66 | +8.3% | -10.4% | 관망 +0.0% / 보유 -39.6% (74일) | 관망 | 진입: volume_spike(n=34, mult=3.53) AND donchian_break(n=83) | 청산: price_below_ma(n=139, kind=ema) OR donchian_low_break(n=18) | 손절 9.5% / 익절 32.2% |
| 13 | `114ad67d25` | 2026-10-11 | 2.00 | 1.69 | 0.03 | -2.1% | -26.3% | -6.5% / 보유 -40.5% (76일) | 관망 | 진입: volume_spike(n=20, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=142, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 14 | `cdcac84052` | 2026-10-09 | 1.79 | 1.66 | 0.06 | +1.2% | -21.9% | -5.0% / 보유 -41.0% (78일) | ETH·XRP | 진입: price_above_ma(n=26, kind=ema) AND volume_spike(n=28, mult=2.52) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=99, kind=sma) | 손절 14.3% / 익절 27.3% / 트레일링 21.4% |
| 15 | `b039f2e9dd` | 2026-12-24 | 1.82 | 1.61 | -0.03 | -2.2% | -23.7% | 관망 +0.0% / 보유 +7.2% (2일) | 관망 | 진입: ma_cross_up(fast=8, slow=144, kind=ema) AND macd_pos(f=14, s=111, sig=10) AND ma_cross_up(fast=37, slow=192, kind=ema) | 청산: price_below_ma(n=33, kind=ema) OR rsi_above(n=25, th=79) OR donchian_low_break(n=7) | 손절 6.7% / 익절 27.3% |
| 16 | `6335aeebf2` | 2026-10-10 | 1.95 | 1.58 | -0.15 | -4.4% | -23.9% | -6.0% / 보유 -40.4% (76일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) |
| 17 | `fd1c453679` | 2026-10-10 | 1.95 | 1.58 | 0.16 | +1.3% | -23.3% | -6.0% / 보유 -40.0% (77일) | ETH·SOL | 진입: volume_spike(n=20, mult=1.54) AND volume_spike(n=15, mult=2.715) AND price_above_ma(n=16, kind=sma) | 청산: price_below_ma(n=55, kind=sma) OR ma_cross_down(fast=8, slow=78, kind=sma) | 익절 27.3% |
| 18 | `d7fb6c9904` | 2026-10-11 | 1.97 | 1.82 | -0.29 | -10.1% | -26.6% | -9.2% / 보유 -40.5% (76일) | 관망 | 진입: volume_spike(n=15, mult=2.369) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 익절 41.1% |
| 19 | `bebc0f755b` | 2026-12-22 | 1.70 | 1.61 | -0.56 | -7.5% | -15.3% | 관망 +0.0% / 보유 +9.0% (4일) | 관망 | 진입: volume_spike(n=52, mult=3.303) AND ma_cross_up(fast=7, slow=56, kind=ema) AND ma_cross_up(fast=48, slow=170, kind=sma) | 청산: price_below_ma(n=57, kind=sma) OR rsi_above(n=20, th=86) | 익절 18.6% / 트레일링 14.0% |
| 20 | `1ece12d1a1` | 2026-12-22 | 1.92 | 1.36 | 1.39 | +16.6% | -9.1% | 관망 +0.0% / 보유 +9.0% (4일) | 관망 | 진입: volume_spike(n=65, mult=3.857) AND ma_cross_up(fast=7, slow=56, kind=ema) AND donchian_break(n=45) | 청산: price_below_ma(n=56, kind=sma) OR rsi_above(n=20, th=86) | 익절 18.6% |
| 21 | `f59edfd496` 🆕 | 2026-12-26 | 1.54 | 1.73 | 0.01 | -3.1% | -23.6% | - | - | 진입: price_above_ma(n=73, kind=ema) AND volume_spike(n=53, mult=3.58) | 청산: ma_cross_down(fast=6, slow=125, kind=sma) | 손절 12.0% / 익절 13.3% / 트레일링 11.6% |
| 22 | `4f7cd897f0` | 2026-10-10 | 2.15 | 1.27 | -0.03 | -1.7% | -23.9% | -6.0% / 보유 -40.3% (76일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=5, slow=109, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 23 | `2391400f7b` | 2026-12-25 | 1.60 | 1.63 | -0.25 | -2.3% | -16.0% | +0.3% / 보유 +2.0% (1일) | XRP | 진입: donchian_break(n=23) AND ma_cross_up(fast=37, slow=39, kind=sma) | 청산: bars_held(n=4) | 손절 11.8% / 트레일링 26.5% |
| 24 | `c28e07ca1d` | 2026-12-21 | 1.61 | 1.59 | 0.54 | +6.7% | -12.7% | -0.5% / 보유 +5.2% (5일) | 관망 | 진입: volume_spike(n=26, mult=3.57) AND donchian_break(n=23) | 청산: price_below_ma(n=20, kind=sma) OR ma_cross_down(fast=10, slow=82, kind=sma) | 익절 57.5% / 트레일링 27.6% |
| 25 | `ed518e2f80` | 2026-10-11 | 2.00 | 1.40 | -0.21 | -6.3% | -22.1% | -7.2% / 보유 -40.5% (76일) | 관망 | 진입: volume_spike(n=12, mult=3.069) AND momentum_pos(n=17, th=0.01) | 청산: ma_cross_down(fast=5, slow=108, kind=sma) OR price_below_ma(n=135, kind=ema) | 손절 20.4% / 익절 29.1% |
| 26 | `88b03c3bd9` | 2026-10-09 | 1.81 | 1.10 | -0.26 | -1.7% | -23.4% | -2.8% / 보유 -40.7% (77일) | 관망 | 진입: low_volatility(n=43, q=0.24) AND donchian_break(n=16) | 청산: price_below_ma(n=39, kind=ema) | 손절 12.0% / 익절 27.3% |
| 27 | `eb0721ddce` | 2026-12-22 | 1.80 | 1.30 | 0.21 | +2.0% | -13.7% | +1.2% / 보유 +9.0% (4일) | BTC | 진입: volume_spike(n=52, mult=3.857) AND low_volatility(n=51, q=0.57) AND macd_pos(f=18, s=129, sig=15) | 청산: price_below_ma(n=57, kind=sma) OR rsi_above(n=20, th=86) | 익절 18.6% |
| 28 | `030e70f004` | 2026-10-10 | 1.87 | 1.25 | -0.57 | -10.3% | -20.9% | -4.7% / 보유 -40.4% (76일) | 관망 | 진입: volume_spike(n=15, mult=3.025) AND momentum_pos(n=17, th=0.01) | 청산: price_below_ma(n=57, kind=sma) OR ma_cross_down(fast=47, slow=239, kind=sma) OR donchian_low_break(n=46) | 익절 29.1% |
| 29 | `e3ee5c4cfd` | 2026-12-19 | 1.69 | 1.39 | -0.37 | -4.2% | -12.7% | 관망 +0.0% / 보유 +7.8% (7일) | 관망 | 진입: donchian_break(n=28) AND ma_cross_up(fast=42, slow=148, kind=sma) AND volume_spike(n=31, mult=3.51) | 청산: bars_held(n=36) | 손절 7.9% |
| 30 | `7a165bbc47` | 2026-12-20 | 1.66 | 1.40 | -0.26 | -3.9% | -17.0% | 관망 +0.0% / 보유 +3.8% (6일) | 관망 | 진입: ma_cross_up(fast=50, slow=161, kind=ema) AND volume_spike(n=46, mult=3.73) | 청산: price_below_ma(n=42, kind=ema) | 손절 18.6% / 익절 27.4% / 트레일링 17.7% |
| 31 | `dc744cfaf5` | 2026-12-19 | 1.54 | 1.46 | 0.01 | -2.9% | -23.7% | -0.5% / 보유 +7.8% (7일) | 관망 | 진입: price_above_ma(n=66, kind=sma) AND volume_spike(n=27, mult=3.66) AND low_volatility(n=58, q=0.67) | 청산: ma_cross_down(fast=24, slow=64, kind=ema) | 손절 23.9% / 익절 65.4% |
| 32 | `e95af7b602` | 2026-12-21 | 1.40 | 1.60 | 0.48 | +3.4% | -10.3% | 관망 +0.0% / 보유 +5.2% (5일) | 관망 | 진입: volume_spike(n=23, mult=3.94) AND momentum_pos(n=84, th=0.1) | 청산: price_below_ma(n=52, kind=sma) | 손절 25.5% / 익절 30.2% / 트레일링 14.7% |
| 33 | `4219f3d82f` | 2026-12-19 | 1.73 | 1.27 | 0.23 | -0.1% | -21.8% | 관망 +0.0% / 보유 +7.8% (7일) | 관망 | 진입: price_above_ma(n=112, kind=ema) AND volume_spike(n=58, mult=3.69) | 청산: donchian_low_break(n=21) | 손절 29.9% / 익절 8.9% / 트레일링 27.9% |
| 34 | `14cb4bc8fe` 🆕 | 2026-12-26 | 1.55 | 1.45 | -0.07 | -2.0% | -10.0% | - | - | 진입: ma_cross_up(fast=40, slow=192, kind=sma) AND macd_pos(f=7, s=19, sig=6) AND volume_spike(n=27, mult=3.23) | 청산: price_below_ma(n=22, kind=ema) OR rsi_above(n=16, th=85) OR bars_held(n=44) | 익절 26.4% |
| 35 | `d1fd07d400` | 2026-12-23 | 1.58 | 1.40 | -0.20 | -6.5% | -22.6% | -0.7% / 보유 +9.2% (3일) | 관망 | 진입: ma_cross_up(fast=46, slow=89, kind=sma) AND donchian_break(n=37) AND donchian_break(n=38) | 청산: price_below_ma(n=118, kind=ema) | 손절 19.1% / 트레일링 13.6% |
| 36 | `8d1874f257` | 2026-12-23 | 1.35 | 1.59 | -0.61 | -12.3% | -28.5% | -1.2% / 보유 +9.2% (3일) | 관망 | 진입: donchian_break(n=29) | 청산: price_below_ma(n=120, kind=ema) OR rsi_above(n=18, th=77) | 익절 24.6% |
| 37 | `e76882e649` | 2026-12-25 | 1.66 | 1.26 | -0.91 | -28.9% | -46.9% | +1.9% / 보유 +2.0% (1일) | BTC·ETH·XRP·SOL | 진입: macd_pos(f=17, s=40, sig=13) AND volume_spike(n=42, mult=1.5) | 청산: bars_held(n=47) OR donchian_low_break(n=18) |
| 38 | `c26508e962` | 2026-12-20 | 1.54 | 1.34 | -0.58 | -12.7% | -29.2% | -1.9% / 보유 +3.8% (6일) | 관망 | 진입: low_volatility(n=12, q=0.56) AND donchian_break(n=13) | 청산: price_below_ma(n=23, kind=ema) |
| 39 | `726332a9e5` | 2026-12-24 | 1.47 | 1.40 | 0.34 | +4.7% | -20.1% | +4.7% / 보유 +7.2% (2일) | BTC·XRP·SOL | 진입: price_above_ma(n=107, kind=sma) AND low_volatility(n=55, q=0.32) AND macd_pos(f=6, s=29, sig=15) | 청산: price_below_ma(n=15, kind=sma) OR rsi_above(n=28, th=90) | 익절 15.8% / 트레일링 29.2% |
| 40 | `55c2ba6c17` | 2026-12-25 | 1.52 | 1.33 | 0.52 | +8.6% | -13.5% | 관망 +0.0% / 보유 +2.0% (1일) | 관망 | 진입: volume_spike(n=44, mult=3.78) AND ma_cross_up(fast=21, slow=154, kind=ema) AND donchian_break(n=23) | 청산: ma_cross_down(fast=23, slow=193, kind=ema) | 손절 8.7% |
| 41 | `08c55dd738` | 2026-12-20 | 1.44 | 1.36 | -0.14 | -4.0% | -15.7% | 관망 +0.0% / 보유 +3.8% (6일) | 관망 | 진입: ma_cross_up(fast=40, slow=137, kind=ema) AND price_above_ma(n=36, kind=sma) AND volume_spike(n=15, mult=2.71) | 청산: donchian_low_break(n=10) | 손절 4.2% |
| 42 | `6ba810fb07` 🆕 | 2026-12-26 | 1.46 | 1.32 | -0.16 | -4.6% | -20.0% | - | - | 진입: donchian_break(n=57) AND volume_spike(n=43, mult=3.0) | 청산: ma_cross_down(fast=31, slow=173, kind=sma) | 손절 9.8% / 익절 24.4% |
| 43 | `da9eba6351` | 2026-12-24 | 1.43 | 1.23 | -0.55 | -11.0% | -25.3% | 관망 +0.0% / 보유 +7.2% (2일) | 관망 | 진입: price_above_ma(n=105, kind=sma) AND volume_spike(n=27, mult=3.29) | 청산: ma_cross_down(fast=47, slow=114, kind=ema) | 트레일링 9.2% |
| 44 | `8b10065c76` | 2026-12-21 | 1.51 | 1.14 | 0.05 | -1.1% | -13.1% | 관망 +0.0% / 보유 +5.2% (5일) | 관망 | 진입: macd_pos(f=20, s=52, sig=24) AND volume_spike(n=24, mult=3.581) AND ma_cross_up(fast=15, slow=98, kind=ema) | 청산: price_below_ma(n=99, kind=sma) OR ma_cross_down(fast=28, slow=144, kind=sma) OR bars_held(n=31) | 손절 27.1% / 익절 40.2% |
| 45 | `5d51dce5de` | 2026-12-23 | 1.34 | 1.25 | 0.13 | +0.9% | -9.9% | 관망 +0.0% / 보유 +9.2% (3일) | 관망 | 진입: donchian_break(n=38) AND volume_spike(n=35, mult=3.37) AND donchian_break(n=98) | 청산: ma_cross_down(fast=22, slow=49, kind=ema) OR rsi_above(n=28, th=79) | 손절 17.0% |

비교 기준(단순 보유) 샤프 — 학습 0.97 · 검증 0.78 · 시험 -1.27

![top equity](top_equity.png)

<details><summary>📖 규칙 설명</summary>

**데이터 나누기** — 과거 시세를 학습(앞 60%) · 검증(다음 20%) · 시험(마지막 20%)으로 나눠요. 전략은 학습 구간 성적으로만 진화하고, 검증 구간으로 입성을 심사해요. 시험 구간은 참고로 보여주기만 해요.

**입성 심사** — ① 검증 구간 샤프가 단순 보유보다 0.5 이상 높을 것 ② 기존 전당 전략과 수익 흐름이 비슷하지 않을 것(상관 0.7 이하) ③ 튼튼함 심사: 숫자 파라미터를 ±15% 흔든 변형 6개도 대체로 좋을 것, 거래 비용이 3배여도 단순 보유보다 나을 것, 4개 코인 중 3개 이상에서 단순 보유보다 나을 것. 하루 최대 3개.

**자리 관리** — 전당은 45자리. 입성 후 42봉(7일) 동안은 보호돼요. 자리가 차면, 보호 기간이 끝난 전략과 신입 중 점수가 가장 낮은 것이 나가요. 보호 기간 뒤 낙폭이 -35%보다 나빠지면 퇴출돼요.

**점수** — 학습·검증 샤프 평균에, 보호 기간이 끝난 전략은 '같은 기간 단순 보유 대비 초과 수익'을 더해요. 하락장에서 현금으로 피한 것도 실력으로 인정돼요.

**체결 가정** — 봉 마감 신호 → 다음 봉 시가 체결, 수수료 0.05% + 슬리피지 0.05%(한쪽), 같은 봉에서 손절·익절이 둘 다 닿으면 손절로 처리. 샤프·CAGR·MDD는 4개 코인의 중앙값.

</details>

백테스트와 졸업은 미래 수익을 보장하지 않습니다. 이 리포트는 투자 권유가 아니에요.