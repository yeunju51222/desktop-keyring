# Desktop Keyring v1.0.0

마우스 커서에 나만의 3D 키링을 달고, 다양한 키링을 수집하고 전시할 수 있는 방치형 데스크톱 위젯입니다.

> 본 배포 버전은 **교수님 평가용 빌드**로, 테스트 편의를 위해 개발자 모드가 기본 활성화되어 있습니다.

---

## 주요 기능

- 마우스 커서 연동 및 키링 물리 효과
- 저금통 및 코인 획득 시스템
- 시리즈별 랜덤 가챠
- 3D 키링 수집 도감
- 3종의 장식장
- 캡슐 분리수거 및 오염 시스템
- 위젯 크기, 위치 및 투명도 설정

---

## 다운로드 및 실행 방법

1. [GitHub Releases](https://github.com/yeunju51222/desktop-keyring/releases/latest) 페이지에서 `DesktopKeyring-v1.0.0-win64.zip` 파일을 다운로드합니다.
2. 다운로드한 ZIP 파일의 압축을 해제합니다.
3. 압축을 해제한 폴더 내의 실행 파일(`261014.exe`)을 실행합니다.

### 지원 환경

- **Windows** (64-bit)

---

## 종료 방법

- **일반 종료**
  - 작업표시줄 우측 하단의 **시스템 트레이 아이콘** 클릭 → `프로그램 완전 종료` 선택
  - 또는 화면의 **`🔑 메인 메뉴`** 버튼 클릭 → `⏻ 완전 종료` 클릭
- **비상 종료**
  - **`Ctrl + Shift + F12`** (어떤 창이 활성화되어 있든 즉시 데이터 저장 후 안전 종료)

---

## 개발자 모드 (평가용 테스트 기능)

현재 배포된 빌드에는 `GameConstants.ENABLE_DEVELOPER_TOOLS = true`가 적용되어 있어 별도의 단축키나 잠금 해제 없이 개발자 모드가 기본 활성화되어 있습니다.

### 진입 방법

1. 프로그램 실행 후 화면 좌측 상단(기본 위치)에 떠 있는 **`🔑 메인 메뉴`** 아이콘을 클릭합니다. *(아이콘은 드래그하여 원하는 위치로 이동할 수 있습니다.)*
2. 열리는 **`🔑 Desktop Keyring 메뉴`** 패널을 **아래로 스크롤**하면 하단에 **`🛠 개발자 테스트`** 영역이 표시됩니다.

### 주요 테스트 기능

- **코인 테스트**
  - `🪙 코인 지급 (+10)`: 보유 코인 10개 즉시 추가
  - `🪙 코인 0 초기화`: 보유 코인을 0개로 초기화
- **캡슐 쓰레기 및 환경오염 테스트** *(테스트로 추가한 캡슐은 분리수거 보상 코인이 지급되지 않습니다.)*
  - `💊 캡슐 +1개`: 캡슐 쓰레기 1개 추가
  - `🗑 통 가득(4개)`: 쓰레기통 가득 참 상태(4개) 설정
  - `⚠️ 오염 시작(5개)`: 쓰레기 범람 및 환경오염 시작 상태(5개) 트리거
  - `☣️ 오염 심화(8개)`: 환경오염 최고치 상태(8개) 트리거
  - `✨ 쓰레기 및 오염 상태 초기화`: 쓰레기 및 오염도 초기화
- **키링 지급·장착 및 가챠 연출 테스트**
  - `◀` / `▶`: 등록된 키링 카탈로그에서 테스트 대상 키링 선택
  - `🎁 선택 +1 지급` / `🎁 선택 키링 x3`: 선택한 키링을 1개 또는 3개 즉시 지급
  - `✨ 선택 즉시 장착`: 선택한 키링 획득 및 마우스 커서에 즉시 장착
  - `🎰 가챠 연출 테스트`: 코인·쓰레기 변동 없이 선택한 키링의 3D 가챠 등장 연출 단독 재생
  - `🎲 내부 캡슐 섞기/배출 테스트`: 코인 차감·보상 지급 없이 가챠 손잡이 회전 및 내부 캡슐 섞임·배출 낙하 연출 테스트
  - `📦 전체 일괄 지급`: 등록된 전체 키링 일괄 지급
  - `⚠️ 장착 전부 삭제`: 현재 장착 중인 키링 보유 수량 삭제
- **진단 및 전체 초기화**
  - `🔊 충돌음 상세 로그: ON/OFF`: 물리 충돌 효과음 디버그 로그 전환
  - `🔄 위젯 외형/키링 DB 다시 불러오기`: 위젯 커스텀 외형 및 키링 카탈로그 DB 다시 불러오기
  - `🗑 전체 데이터 초기화 (최초 설치 상태)`: 확인 창 승인 후 코인·인벤토리·쓰레기·설정 등 모든 진행 데이터를 최초 설치 상태로 초기화

---

### 저작권 및 외부 에셋 이용 안내

본 프로젝트는 대학 수업의 기말 과제를 목적으로 제작된 비영리 학생 프로젝트입니다.

프로젝트의 시스템 및 기능 구현을 중심으로 개발하였으며, 일부 3D 모델은 AI 생성 도구를 활용하여 제작하거나 외부 제작자의 에셋을 사용하였습니다.

프로젝트에 등장하는 포켓몬(Pokémon), 먼작귀(Chiikawa) 등의 캐릭터 및 관련 지식재산권은 각 권리자에게 귀속되며, 외부 에셋의 저작권 또한 해당 제작자에게 귀속됩니다.

본 프로젝트는 공식 제품이 아니며, 해당 IP의 권리자와 제휴 관계가 없습니다. 상업적 목적이나 수익 창출을 목적으로 제작되지 않았습니다.

저작권과 관련된 문제가 확인될 경우 해당 콘텐츠를 수정하거나 삭제하겠습니다.

### 외부 3D 에셋 출처 (Credits)

- **돌 트레이**: [Organic Ceramic Tray](https://skfb.ly/pKCAG) by [Santiago Adrio](https://sketchfab.com/santiagoadrionieto98)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (Unity URP 머티리얼 교체, 프리팹화 및 런타임 스케일 정규화 적용; 원본 메쉬 형태 유지)
- **타공판**: [IKEA Pegboard](https://skfb.ly/oWwNL) by [jowilam](https://sketchfab.com/jowilam)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (배치 방향 회전 조정 및 스케일/물리 콜라이더 연동; 원본 메쉬 변형 없음)
- **돼지 저금통**: [Piggy Bank Glass](https://skfb.ly/6UJAV) by [tomgeurts](https://sketchfab.com/tomgeurts)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (프리팹화, 회전·스케일 정규화 및 URP 투명 머티리얼/내부 코인 연출 연동)
- **가챠 머신**: [Gachapon Machine](https://skfb.ly/otKLB) by [Stephanie V](https://sketchfab.com/Booftus)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (원본 모델에서 본체와 손잡이 레버 파츠 분리 및 개별 프리팹화, 회전·스케일 정규화 및 내부 캡슐 애니메이션 연동)
- **쓰레기통**: [Office Cubical Trash Bin](https://skfb.ly/onMzF) by [gongarth](https://sketchfab.com/gongarth)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (Unity URP 머티리얼 교체, 프리팹화 및 런타임 스케일 정규화 적용; 원본 메쉬 형태 유지)
- **먼작귀 캐릭터**: [chiikawa and friends](https://skfb.ly/ptZCv) by [Nini](https://sketchfab.com/doniisw)
  - 라이선스: [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)
  - 수정 여부: 수정 있음 (묶음 모델에서 치이카와·하치와레·우사기 3종 캐릭터 개별 프리팹 분리, 회전·스케일 정규화 및 키링 고리·물리 연동)
- **몬스터볼**: [Pokemon Basic Pokeball](https://skfb.ly/6SpFE) by [JMGameDev](https://sketchfab.com/JMGameDev)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (Unity URP 머티리얼 교체, 프리팹화, 회전·스케일 정규화 및 키링 고리·물리 연동)
- **이브이**: [Eevee Pokemon](https://skfb.ly/oo6xP) by [selgrayshade](https://sketchfab.com/selgrayshade)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (회전·스케일 정규화 및 키링 고리·물리 연동; 원본 메쉬 변형 없음)
- **팽도리**: [ナエトル　ヒコザル　ポッチャマ　Turtwig　Chimchar　Piplup](https://skfb.ly/oPWBC) by [JUN汁ｗ](https://sketchfab.com/junjiruw)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (3종 묶음 모델에서 팽도리 개체만 개별 프리팹으로 분리, 회전·스케일 정규화 및 키링 고리·물리 연동)
- **엘풍**: [Whimsicott (Pokemon)](https://skfb.ly/6WzTF) by [CoryRichards](https://sketchfab.com/CoryRichards)
  - 라이선스: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
  - 수정 여부: 수정 있음 (Unity URP 머티리얼 교체, 프리팹화, 회전·스케일 정규화 및 키링 고리·물리 연동)

### 외부 효과음 출처 (Audio Credits)

- **가챠 머신 작동 효과음**: [Drop Coin](https://pixabay.com/sound-effects/film-special-effects-drop-coin-384921/) by `freesound_gamestudio` (Pixabay)
  - 라이선스: [Pixabay Content License](https://pixabay.com/service/license-summary/)
  - 수정 여부: 수정 없음 (원본 파일 사용)
- **키링 획득 효과음**: [Level up!](https://pixabay.com/sound-effects/level-up-523624/) by `Tithuh` (Pixabay)
  - 라이선스: [Pixabay Content License](https://pixabay.com/service/license-summary/)
  - 수정 여부: 수정 없음 (원본 파일 사용)
