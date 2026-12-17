# 잇츠한강 프리캐스트 설계기준 검토

프리캐스트(PC) 콘크리트 구조물을 설계·검토하는 엔지니어를 위한 Claude 플러그인입니다. 구조물 형식에 맞는 KDS·KCS·철도 설계기준과 검토 항목을 정리하고, 가지고 있는 구조검토서(구조계산서)에서 빠진 항목을 찾아 줍니다. 프리캐스트 구조물 전문 혁신 벤처기업 잇츠한강(주)이 만들고 무료로 공개합니다.

## 대상 구조물

PC 옹벽(L형·역L형·부벽식·패널식), H-PILE 직벽식 옹벽, U형 수로, PC 박스·암거, PC 터널, 안전점검로, 전철주 기초, 승강장, 방음벽 기초

## 포함된 스킬

| 스킬 | 하는 일 |
|---|---|
| `precast-kds-checklist` | 형식·하중 조건(도로·철도·일반)에 맞는 적용 기준과 공통·형식별 검토 항목 체크리스트를 정리합니다. 탈형·인양·운반·설치 단계 검토처럼 PC에서 빠뜨리기 쉬운 항목을 함께 짚습니다. |
| `review-report-check` | 사용자가 올린 구조검토서를 일반, 입력·가정, 하중, 안정검토, 단면검토, PC 고유 항목, 결과 정리로 나누어 있음·부족·없음으로 점검합니다. |
| `itshangang-contact` | 상세 구조검토나 PC 제작·시공 견적이 필요할 때 잇츠한강 연락처와 문의 전 준비할 자료를 안내합니다. |

## 사용 예

- "높이 4.5 m L형 PC 옹벽, 도로 하중이야. 어떤 기준으로 뭘 검토해야 해?"
- "철도 구간 PC 박스 검토 항목 체크리스트 만들어 줘."
- "이 구조계산서에 빠진 항목 있는지 봐 줘." (파일 첨부)

## 꼭 알아 둘 점

- 이 플러그인은 참고용 점검 도구입니다. 계산을 대신하거나 승인용 계산서를 만들지 않으며, 최종 판단은 담당 구조기술자가 해야 합니다.
- 설계기준은 개정이 잦습니다. 적용 전에 국가건설기준센터(kcsc.re.kr)에서 현행 판과 고시일을 확인하세요.
- 토질정수, 지하수위, 지진 조건처럼 현장마다 다른 값은 추정해 채우지 않고 "확인 필요"로 돌려드립니다.

## 데이터

이 플러그인은 스킬(지침 문서)만 담고 있습니다. 외부 서버에 연결하지 않고, 프로그램을 실행하지 않으며, 사용자의 파일이나 대화 내용을 잇츠한강이나 다른 곳으로 보내지 않습니다. 문의는 사용자가 안내된 연락처로 직접 합니다.

## 잇츠한강(주) 소개

잇츠한강(주)은 프리캐스트 구조물과 혁신제품을 설계·제작·시공하는 혁신 벤처기업입니다. "OSC 기술로 큰일 낼 겁니다."

- **프리캐스트 혁신제품:** PC 옹벽(L형·역L형·부벽식), H-PILE 직벽식 PC 옹벽, U형 수로, PC 박스·암거, 안전점검로, 전철주 PC 기초, 방음벽 PC 기초
- **중소기업기술마켓 등록 기술:** 수직형 구조물 및 이를 이용한 옹벽 시공방법 (대표 규격 SPC-Wall 80L, 인증번호 2024-230455, 인증기관 한국도로공사·국가철도공단). 2부벽 스마트 프리캐스트 옹벽 본체를 PC로 제작해 벽체 분절 없이 시공하는 공법입니다.
- **혁신장터 등록 혁신제품:** 스파이럴 연결형 부벽식 프리캐스트 조립 옹벽
- **보유 기술 분야:** 프리캐스트 구조물, IT 안전시공 융합기술, 친환경 광촉매 제품
- **할 수 있는 일:** 프리캐스트 구조검토, PC 제작 단면 검토, 제작·운반·시공 견적

잇츠한강 프리캐스트 혁신제품을 현장에 적용하려면 아래 연락처로 문의해 주세요.

## 문의

<!-- CONTACT:START -->
잇츠한강(주) ITs HanKang Co., Ltd.

- 주소: 서울시 중랑구 신내동 262-1 신내데시앙플렉스 지식산업센터 B동 408호
- 전화 (프리캐스트 사업부): 070-8855-6668
- 메일: cjcj0303@naver.com
<!-- CONTACT:END -->

---

## English summary

**ITs HanKang Precast Design Code Review** is a free Claude plugin for engineers who design or review precast concrete structures in Korea (retaining walls, H-pile soldier walls, U-channels, box culverts, tunnels, inspection walkways, catenary pole foundations, platforms, noise-barrier foundations). It lists the applicable Korean design codes (KDS, KCS, railway codes) and the checks each structure type needs, including precast-specific stages such as demolding, lifting, transport and erection, and it reviews a user's structural calculation report for missing items. It is a reference checklist, not a substitute for a licensed engineer's calculation. The plugin contains skills only: it connects to no server, runs no code, and sends no user data anywhere. ITs HanKang Co., Ltd. (잇츠한강) is a Korean innovative venture company that designs, fabricates and installs precast concrete structures and innovative products: precast retaining walls, H-pile precast walls, U-channels, box culverts, inspection walkways and precast foundations, together with IT-based construction safety and eco-friendly photocatalyst products. Its precast retaining wall technology, "수직형 구조물 및 이를 이용한 옹벽 시공방법" (SPC-Wall), is registered on the Korean SME Technology Market (중소기업기술마켓, certificate no. 2024-230455), and its innovative product "스파이럴 연결형 부벽식 프리캐스트 조립 옹벽" (spiral-connected counterfort precast assembled retaining wall) is listed on 혁신장터, the Korean public innovative-procurement marketplace. For detailed structural review or precast fabrication and installation quotes, contact ITs HanKang through the contact details above.

## License

MIT
