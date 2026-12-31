# ArduCopter 파라미터·PID 계산기

프레임·모터·배터리·프로펠러 구성을 고르면 **ArduCopter 4.7 / 4.6 / 4.5 이하 호환 초기 파라미터와 PID 출발값**을 계산해 Mission Planner용 `.param` 파일로 내려 주는 단일 HTML 브라우저 도구입니다.

**라이브 웹 앱 → https://dronebuilder-lab.github.io/arducopter-pid-calculator/**

설치도 로그인도 필요 없습니다. 위 주소를 브라우저(PC·모바일 모두)에서 열면 바로 계산기가 뜹니다.

## 주요 기능

- **112개 부품 빌더 DB** — EFT, Holybro, T-Motor, MAD, Hobbywing 등 프레임·모터·ESC 공식 스펙을 브랜드 → 모델로 고르면 추력·중량·프롭·배터리 조건이 자동 반영됩니다.
- **Hobbywing 일체형 추진계 자동 연동** — XRotor X6 / X6 Plus / X8 / X9 / X9 Plus / X11 / X11 Plus / X13을 고르면 내장 ESC 모델·고정 PWM 구간(1100–1940 µs 등)·세트 프로펠러가 자동으로 들어갑니다.
- **`.param` 생성** — 실시간 파라미터 미리보기와 함께 **⬇ .param 파일 저장**, **⧉ 전체 복사**로 Mission Planner Initial Parameters에 바로 붙여넣을 수 있습니다.
- **기체별 프리셋** — 직접 설정(Quad X · 10in · 4S), EFT E410S, EFT X6100, Holybro X500 V2 ARF, 5in 프리스타일.
- **전 탭 실무 설명** — 프레임·세이프티·링크·모터·ESC·배터리·페일세이프·PID·필터·Loiter·RTL·노치·모드·채널·AutoTune까지 각 항목에 공식 문서(DOC)·ArduPilot MethodicConfigurator 계산식(MCC)·경험적 출발값(EST) 출처 표시와 현장 설명이 붙어 있습니다.

## 사용 방법

1. 브라우저에서 라이브 주소를 엽니다. (단일 HTML 파일, 설치 없음)
2. **00 부품 빌더**에서 프레임·모터/ESC(또는 일체형 추진계)를 고르거나, 상단 **PRESET**에서 가까운 기체를 선택합니다.
3. 중량·배터리·프롭 등 세부 값을 실제 계측값으로 맞춥니다.
4. **⬇ .param 파일 저장** 또는 **⧉ 전체 복사**로 결과를 받아 Mission Planner의 Initial Parameters에 적용합니다.

## 면책 안내

> **필독 · 참고용 보조 도구 안내**
>
> 이 계산기는 초기 세팅을 돕는 **참고용 보조 도구**이며, 산출값은 출발점일 뿐 비행 안전이나 최적 비행성을 보장하지 않습니다.
> **IMU·나침반·RC 스틱 보정, 모터 순서·회전 방향, 페일세이프 동작**은 반드시 별도로 진행·확인하세요.
> 이 계산기 값을 적용해 발생한 추락·파손·인명 **사고의 책임은 사용자 본인에게 있습니다.**

- 안전 안내: 이 계산기는 첫 비행 전 **출발점**을 만듭니다. ACC·자이로 캘리브레이션, RC 캘리브레이션, 모터 순서·회전 방향, 프로펠러 장착, 배터리 전압·전류 스케일, 페일세이프 동작을 지상에서 확인한 뒤 **Stabilize**에서 짧게 이륙하세요. 발진이 보이면 즉시 착륙해 `ATC_RAT_RLL/PIT_P·I·D`를 50%씩 낮추고 다시 시도합니다. 프리셋의 중량은 공식 스펙 기반 **추정치**이므로 실제 계측 중량으로 고치세요.
- 검증 기준: ArduPilot-4.7 브랜치 소스, Copter-4.6.3 태그, 공식 Copter 문서, MethodicConfigurator 배포 JSON, 각 기체 제조사 스펙.

## 제작 · 운영

**드론빌더랩** — 무인기(드론)·UGV·USV 제작·조립·비행 교육
Instagram [@dronebuilder.lab](https://www.instagram.com/dronebuilder.lab/)
