# 06. 테스트 및 결과

> **현재 상태** — 보드·앱 동시 촬영 영상(GIF)으로 R1~R3, R4(스위치), R5, R6, R8, R9를 확인했고, 2026-12-07에 E5V·DAC 출력(R7) 멀티미터 실측, R 패킷 로그, 레지스터 값(ST-LINK)을 추가했습니다. 2026-12-08에 엔코더 회전·누름(R4)을 보드·앱 동시 촬영으로 확인했습니다. 증거(사진·영상·로그)가 없는 항목은 성공으로 적지 않았습니다.
>
> 표시: **[실측]** 보드에서 측정·관찰 / **[계산]** 설정값으로 계산 / **[예정]** 아직 측정 안 함

---

## 0. 검증 매트릭스

| # | 요구사항 | 검증 방법 | 합격 기준 | 결과 | 증거 |
|---|---|---|---|---|---|
| R1 | 앱 ↔ 보드 블루투스 연결 | 앱에서 HM-10 연결 | 연결 후 R 값이 앱에 갱신 | [실측] 연결 후 R 화면 값 갱신 | [r_sync.gif](images/readme/r_sync.gif) |
| R2 | R: 가변저항·조도 | 노브 돌리기, 센서 가리기 | 앱 값이 0~4095 범위에서 따라 변함 | [실측] 가변저항 0 ↔ 4095, 조도 약 3500 → 600 (가림) | [r_sync.gif](images/readme/r_sync.gif) ①② |
| R3 | R: 온도 2종 | TC1047·HDC1080 값 비교 | 두 값이 실내 온도 범위, 손을 대면 함께 오르내림 | [실측] TC1047 약 21.5~22.8 °C, HDC1080 약 26.5~26.9 °C, 손을 대면 둘 다 오르고 떼면 내려감. 두 값 차이(약 4~5 °C)는 TC1047A 자체 오차(25 °C에서 최대 ±2 °C, TC1047A 데이터시트 DS21498D p.1), 센서 위치(보드 위 TC1047 / 외부 모듈 HDC1080), HDC1080 히터 설정(05 이슈 9)이 겹친 것으로 봄 | [r_sync.gif](images/readme/r_sync.gif) ③④ |
| R4 | R: 엔코더·스위치 | 엔코더 돌리기, SW 누르기 | 카운트 증감, 스위치 상태 0/1 | [실측] 스위치: SW1~SW4 누름 → 앱 아이콘 켜짐 · [실측] 엔코더 회전: 한 방향 0 → 10, 반대 방향 10 → 0으로 1씩 증감, 빠르게 돌리면 35까지 증가 · [실측] 엔코더 누름: 24 → 0 | [r_sync.gif](images/readme/r_sync.gif) ⑤, [encoder_sync.gif](images/testing/encoder_sync.gif), [encoder_press.gif](images/testing/encoder_press.gif) |
| R5 | W: RGB LED | 앱 컬러 휠로 색 바꾸기 | 지정한 색으로 바뀜 | [실측] RGB 색 제어 확인 (2026-11-20, 05 문서 1-2절 수정 후) | [w_sync.gif](images/readme/w_sync.gif) ③ |
| R6 | W: 서보 | −90°, 0°, 90° 전송 | 세 위치로 이동 | [실측] 90 → −90 → 0 전송에 따라 회전 | [w_sync.gif](images/readme/w_sync.gif) ① |
| R7 | W: DAC | 0, 2095, 4095 전송 (P1에 부하 없이) | VOUT ≈ E5V × 값 / 4096 | [실측] E5V 4.775 V 기준 **0.008 / 2.460 / 4.771 V** (계산 0 / 2.442 / 4.774 V, 차이 1 % 이내) | [3절](#3-실측-결과와-남은-항목) 멀티미터 사진 |
| R8 | W: CLCD | 1줄·2줄 문자열 전송 | 보낸 문자열 그대로 표시 | [실측] `test1`·`test2`, 16글자 `abcdefghijklmnop` 표시 (05 문서 1-1절 수정 후) | [w_sync.gif](images/readme/w_sync.gif) ②, [w_packet_log.gif](images/readme/w_packet_log.gif) ③④ |
| R9 | 패킷 형식 | Tera Term 로그 | 16진수 덤프와 `STX_OK`~`ETX_OK` | [실측] W 패킷 4종(서보·DAC·CLCD1·CLCD2) 모든 필드 OK · R 패킷 7종 50 ms 간격 (`R_LOG` 빌드) | [w_packet_log.gif](images/readme/w_packet_log.gif), [R 로그](logs/r_packet_log_2026-12-07.txt) |

---

## 1. 테스트 환경

| 구분 | 내용 |
|---|---|
| 보드 | NUCLEO-F103RB + NUCLEO EVB v2 |
| 통신 | HM-10 (BLE) ↔ USART1 9600 bps, 스마트폰 앱 |
| 로그 | USART2 115200 bps → ST-LINK 가상 COM → Tera Term |
| 계측기 | 디지털 멀티미터, CubeIDE 디버거(SFR) |
| 앱 | NUCLEO EVBDemo BLE (교재 제공 Android 앱) |

---

## 2. 계산값 (설정으로 정해지는 값)

| 항목 | 계산값 | 근거 |
|---|---|---|
| R 패킷 간격 | 50 ms (TIM2 1 ms × 50) | [계산] `MX_TIM2_Init`, `HAL_TIM_PeriodElapsedCallback` |
| 장치 1개 갱신 주기 | 350 ms (7개 순환) | [계산] |
| R 패킷 전송 시간 | 7바이트 7.3 ms ~ 10바이트 10.4 ms | [계산] 9600 bps, 1바이트 10비트 |
| ADC 3채널 1회 | 94.5 µs | [계산] (239.5 + 12.5) / 8 MHz × 3 |
| 서보 PWM | 50 Hz, 펄스 550~2360 µs | [계산] TIM4 1 MHz / 20000 |
| RGB PWM | 약 1.96 kHz, 256단계 | [계산] TIM3 center-aligned |
| SPI2 | 1 MHz, Mode 1 | [계산] 32 MHz / 32 |
| I2C1 | 400 kHz | [계산] |
| HDC1080 변환 | 12.85 ms (온도 6.35 + 습도 6.50) | HDC1080 데이터시트 p.5 |

**레지스터 확인 [실측] (2026-12-07):** 펌웨어 동작 중 ST-LINK로 레지스터를 직접 읽었습니다 (STM32CubeProgrammer CLI, SWD hot-plug 읽기, 주소는 `stm32f103xb.h`의 BASE 정의 기준). 원본 값: [logs/sfr_dump_stlink_2026-12-07.txt](logs/sfr_dump_stlink_2026-12-07.txt)

| 레지스터 | 읽은 값 | 의미 | 설정 의도와 비교 |
|---|---|---|---|
| TIM2 PSC / ARR | `0x3F` / `0x3E7` | 64 MHz ÷ 64 ÷ 1000 = 1 kHz | ✅ 1 ms 인터럽트 (DIER UIE = 1) |
| TIM3 CR1 | `0xE1` | CMS = 11, ARPE, CEN | ✅ center-aligned |
| TIM3 PSC / ARR / CCER | `0x3F` / `0xFF` / `0x111` | 1 MHz ÷ (2 × 255) ≈ 1.96 kHz, CH1~3 출력 | ✅ RGB PWM 1.96 kHz |
| TIM4 CCER | `0x30` | CC2E = 1, **CC2P = 1** | ✅ 극성 LOW (NPN 반전 보정) |
| TIM4 PSC / ARR / CCR2 | `0x3F` / `0x4E1F` / `0x5DC` | 1 MHz, 20 ms 주기, 펄스 1500 µs | ✅ 서보 50 Hz |
| SPI2 CR1 | `0x365` | CPHA = 1, CPOL = 0, MSTR, BR = 100(÷32), SSM·SSI, SPE | ✅ Mode 1, 1 MHz |
| USART1 BRR / CR1 | `0x1A0B` / `0x202C` | 64 MHz ÷ (16 × 416.69) ≈ 9600 bps, UE·TE·RE·RXNEIE | ✅ HM-10 9600, 수신 인터럽트 |
| ADC1 CR1 / CR2 | `0x100` / `0x1E0103` | SCAN, ADON·CONT·DMA, SWSTART | ✅ 연속 변환 + DMA |
| ADC1 SMPR2 / SQR1 / SQR3 | `0x703F` / `0x200000` / `0x1020` | CH0·1·4 = 239.5 사이클, 변환 3개, 순서 CH0 → CH1 → CH4 | ✅ 가변저항 → 조도 → TC1047 |
| DMA1 Ch1 CCR / CPAR | `0x5AF` / `0x4001244C` | EN, TC·HT·TE 인터럽트, **CIRC = 1**, MINC, 16 → 16비트, 주소 = ADC1→DR | ✅ ADC + DMA circular |
| AFIO MAPR | `0x02000C02` | I2C1 remap(PB8/PB9), TIM3 full remap(PC6~), SWD만 사용 | ✅ 핀 할당표와 같음 |

**R 패킷 로그 [실측] (2026-12-07):** `R_LOG`를 1로 바꾼 빌드로 USART2를 4초 동안 받아 R 패킷 **79개**(약 50 ms마다 1개)를 확인했습니다. 장치는 V → P → T → I → R → L → E 순서로 돌고, 예를 들어 `02 52 54 04 00 2B BB 41 03`은 STX · 'R' · TC1047 · 길이 4 · float 23.40 °C · ETX입니다. 측정 후 원래 펌웨어(`R_LOG 0`)로 되돌렸습니다. 원본 로그: [logs/r_packet_log_2026-12-07.txt](logs/r_packet_log_2026-12-07.txt)

---

## 3. 실측 결과와 남은 항목

**멀티미터 실측 (2026-12-07, USB + DC 어댑터 전원)**

| 항목 | 측정 위치 | 결과 | 계산 (E5V × 값 / 4096) |
|---|---|---|---|
| E5V 전압 | TP4(GND) – D3 애노드 (EVB 회로도 p.1, p.2) | **4.775 V** | — |
| DAC 0 | TP1(GND) – TP2(VOUT) (EVB 회로도 p.2) | 0.008 V | 0 V |
| DAC 2095 | 〃 | **2.460 V** | 2.442 V |
| DAC 4095 | 〃 | **4.771 V** | 4.774 V |

| DAC 2095 → 2.460 V | DAC 4095 → 4.771 V |
|:---:|:---:|
| <img src="images/testing/dac_2095_2v460.jpg" width="240"> | <img src="images/testing/dac_4095_4v771.jpg" width="240"> |

- DAC 출력은 **E5V 기준식**과 1 % 안에서 맞습니다 (DAC7512 데이터시트 p.11: 기준 전압 = VDD). 코드의 `DAC_V = data × 3.3 / 4096`로 계산하면 4095일 때 3.30 V로 기록되어 **실제(4.771 V)의 약 69 %**입니다 → [05 문서](05_troubleshooting.md) 이슈 6의 실측 근거.
- 주의: P1 단자에 LED를 꽂은 채로 재면 LED가 출력을 붙잡아 2095 → 1.845 V, 4095 → 1.924 V로 나왔습니다. DAC 출력 확인은 P1에 부하가 없는 상태에서 합니다.

**엔코더 [실측] (2026-12-08, 보드와 앱 Control 화면 동시 촬영)**

| 회전: 0 → 10 → 0, 빠르게 0 → 35 | 누름: 24 → 0 |
|:---:|:---:|
| <img src="images/testing/encoder_sync.gif" width="280"> | <img src="images/testing/encoder_press.gif" width="280"> |

- 노브를 한 방향으로 돌리면 앱 Encoder 값이 0 → 10, 반대로 돌리면 10 → 0으로 1씩 바뀌고, 빠르게 돌리면 0 → 35까지 따라 올라갑니다 (EXTI PC12/PA15, [04 문서](04_firmware_implementation.md) 4-1절).
- 노브를 누르면 24였던 값이 0이 됩니다 (EXTI PA8 하강 에지 → 카운트 0).
- 값은 50 ms마다 도는 R 패킷 중 'E'(엔코더) 차례에 갱신됩니다 (장치 1개 갱신 주기 350 ms, 2절).

**남은 항목**

| 항목 | 방법 | 기대값 |
|---|---|---|
| HDC1080 히터 영향 | 히터를 끈 뒤(05 이슈 9) 같은 시점의 TC1047·HDC1080 온도 비교 | 차이가 줄면 히터 영향 |
| HDC1080 풀업 | 전원 끄고 모듈 SCL–3V3 저항 | 수 kΩ (없으면 개방) |

---

## 4. 리소스 사용량

빌드 산출물 `Debug/88-2.EVB_DEMO2_RW.elf`의 섹션 크기 기준입니다 (2026-11-20 최종 빌드: 수신 판별 수정 + R_LOG 0, GNU Tools for STM32 14.3, -O0).

| 영역 | 구성 | 크기 | 사용률 |
|---|---|---|---|
| **Flash** | `.isr_vector` 268 + `.text` 46,576 + `.rodata` 1,204 + `.ARM`/init/fini 16 + `.data` 초기값 468 | **48,532 B (47.4 KiB)** | **37.0 %** / 128 KiB |
| **RAM (정적)** | `.data` 468 + `.bss` 1,276 | 1,744 B | 8.5 % / 20 KiB |
| **RAM (예약 포함)** | 정적 1,744 + Heap 0x200 + Stack 0x400 | **3,280 B (3.2 KiB)** | **16.0 %** / 20 KiB |

---

## 5. 한계

1. 메인 루프가 패킷을 해석하는 동안 들어온 패킷은 버립니다. 앱에서 값을 연속으로 바꾸면 중간 값 일부를 건너뛸 수 있습니다 (마지막 값은 반영, [05 문서](05_troubleshooting.md) 1-2절). 모두 살리려면 더블 버퍼·링버퍼가 필요합니다.
2. 체크섬이 없어 통신 오류를 검출하지 못합니다.
3. 메인 루프가 HDC1080 측정(15 ms)마다 멈춰 W 패킷 처리가 늦어질 수 있습니다.
4. 센서 절대값(온도·조도)은 기준 장비와 비교하지 않았습니다.

## 6. 재현 방법

1. NUCLEO-F103RB를 EVB 보드에 체결, HM-10 헤더 P12 연결
2. STM32CubeIDE에서 프로젝트를 열고 Debug 구성으로 빌드 → 다운로드
3. Tera Term: ST-LINK 가상 COM 포트, 115200 bps 8N1 → 부팅 시 `88-2.EVB_DEMO2_RW` 출력 확인
4. 스마트폰 앱에서 HM-10에 연결 → R 값 갱신 확인 → W 명령 전송 후 Tera Term에 `STX_OK` ~ `ETX_OK` 확인
