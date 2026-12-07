# tico-care-dashboard

칠칠공 오퍼레이션 대시보드 — 티코·세븐·부부가 챙기는 42개 항목을 한 화면에서 보는 정적 사이트입니다.

> **공개 저장소 주의**: 이 저장소는 Public입니다. `data/*.json`에는 고객 실명·주문번호·연락처·이메일·상세주소·계좌번호를 원문으로 넣지 않고 반드시 마스킹합니다(예: `전*록`, `010-****-5770`, `g***@gmail.com`, 주문번호 생략).
디자인·레이아웃·상호작용은 `index.html` 하나에 있고, 내용은 담당자별 JSON 세 파일에 나뉘어 있습니다.
데이터를 고칠 때는 `index.html`을 건드리지 않고 `data/*.json`만 수정하면 됩니다.

```
.
├── index.html                      # 화면(스타일 + 스크립트). 데이터는 열 때 fetch
├── data/
│   ├── tico.json                   # 티코 담당 24건 + 타임라인 + 마감 캘린더 + 구역 핀
│   ├── seven.json                  # 세븐 담당 8건 + 타임라인
│   └── bubu.json                   # 부부 담당 10건 + 타임라인
├── assets/
│   └── isometric-office-room.png   # 방 이미지 (1280×840, 방 핀 좌표의 기준)
└── robots.txt                      # 검색엔진 전체 차단
```

## 동작 방식

1. 페이지를 열면 `index.html`이 `data/tico.json`, `data/seven.json`, `data/bubu.json`을
   `Promise.all`로 동시에 받아옵니다 (`?v=${Date.now()}`로 브라우저 캐시를 우회, `cache: 'no-store'`).
2. 세 파일의 `items`를 합쳐 42개 카드를 그리고, `timeline`은 시각순으로 합치며 같은 일정은 한 번만 남깁니다.
3. 상단 동기화 바와 푸터에 각 담당자 파일의 `meta.updatedAt`(최근 갱신 시각)이 표시됩니다.
4. 카드의 `확인함` 표시는 서버에 저장되지 않고 브라우저 `localStorage`(`ticoDashChecked.v1`)에만 남습니다.
   기기·브라우저가 다르면 확인 표시는 공유되지 않습니다.

## data/*.json 스키마

```jsonc
{
  "meta": {
    "key": "tico",                          // 담당자 키. 파일 안 항목의 owner가 됩니다.
    "name": "티코",
    "role": "메인 비서 · 총괄",
    "color": "#C9543A",                     // 카드·핀·칩 색
    "initial": "티",
    "updatedAt": "2026-11-30T13:15:00+09:00", // 상단/푸터에 표시되는 최근 갱신 시각 (필수)
    "note": "지원사업·메일·타닥·SNS 총괄",     // 툴팁 보조 설명
    "itemCount": 20,
    "snapshot": {                           // 기준 시각. tico.json에만 있으면 됩니다.
      "date": "2026-11-30",
      "time": "13:15",
      "label": "2026년 11월 30일 월요일",
      "tz": "Asia/Seoul",
      "note": "노션 미조회 · 비밀번호·계좌 등 민감정보 제외"
    }
  },
  "bubble": {                               // 방 안 담당자 핀을 눌렀을 때 말풍선
    "text": "…",
    "cta": "티코 담당만 보기",
    "filter": { "owner": "tico" }
  },
  "items": [
    {
      "id": "g1",                           // 전체에서 유일해야 함
      "cat": "grant",                       // grant | store | mail | tadak | sns
      "owner": "tico",                      // meta.key와 같아야 함
      "title": "대구시 자영업자 고용보험 지원금",
      "sub": "보험료의 10% · 월 4,100원",
      "status": "회신 감시 중",
      "tone": "watch",                      // done|watch|need|wait|sched|progress|paused|todo|auto|care
      "auto": true,                         // 선택: 자동 감시·스케줄 배지/필터
      "needs": false,                       // 선택: 대표님 확인 대기
      "paused": false,                      // 선택: 일시 중단
      "tags": ["접수 11/17", "6일째 무응답"],
      "detail": [["접수", "11/17 11:20 …"], ["감시", "…"]]  // [라벨, 내용] 쌍
    }
  ],
  "timeline": [                             // 이 담당자가 들어가는 일정만. 여러 파일에 같으면 한 번만 표시
    { "t": "07:35", "label": "아침 브리핑", "owners": ["tico"], "note": "…", "paused": false }
  ],
  "dues": [                                 // 선택: 다가오는 마감. tico.json에 모아 두었습니다.
    { "date": "2026-12-10", "title": "청년 중개수수료 결과 발표", "note": "10:00 자동 확인" }
  ],
  "zones": [                                // 선택: 구역 핀 (tico.json 전용)
    { "key": "grantZone", "name": "지원사업 보드", "role": "구역 · 환급·정산",
      "color": "#C0952F", "initial": "🏛️", "text": "…", "cta": "지원사업만 보기",
      "filter": { "cat": "grant" } }
  ]
}
```

### 업데이트 규칙

- **항목을 고칠 때**: 담당자 파일의 `items`만 수정하고 `meta.updatedAt`을 현재 시각(ISO 8601, `+09:00`)으로 바꿉니다.
  그러면 상단 동기화 바와 푸터의 갱신 시각이 함께 움직입니다.
- **전체 스냅샷 시각**: `tico.json`의 `meta.snapshot.date`·`time`을 고칩니다. 히어로의 "○○ 기준", 타임라인의 "지금" 위치,
  마감 D-day, 카드 하단 기준 시각이 모두 이 값에서 계산됩니다.
- **항목 추가**: `id`는 전체 파일에서 유일하게, `cat`은 `grant·store·mail·tadak·sns` 중 하나로 넣습니다.
  `owner`가 파일의 `meta.key`와 다르면 콘솔 경고와 함께 파일 담당자로 맞춰집니다.
- **일정 추가**: 해당 담당자 파일의 `timeline`에 넣습니다. 두 담당자가 함께하는 일정은 두 파일 모두에 넣어도
  같은 `t`+`label`이면 한 줄로 합쳐집니다.
- `index.html`은 데이터 구조가 바뀌지 않는 한 수정할 필요가 없습니다.

## 로컬에서 보기

`fetch`로 JSON을 읽기 때문에 파일을 더블클릭(`file://`)하면 브라우저가 막습니다. 폴더에서 간단한 서버를 띄우세요.

```bash
python3 -m http.server 8000
# http://localhost:8000
```

## 배포 (GitHub Pages)

- **라이브 주소: https://koapex.github.io/tico-care-dashboard/**
- 이 저장소(공개)의 `main` 브랜치 루트(`/`)를 GitHub Pages로 배포합니다. 빌드 없이 정적 파일 그대로 올라갑니다.
- `data/*.json`만 고쳐 커밋·푸시하면 다음 접속 때 새 내용이 반영됩니다(파일명이 같아도 `index.html`이 `?v=` 타임스탬프로 캐시를 우회).
- GitHub Pages는 커스텀 응답 헤더를 지원하지 않으므로, 검색 노출 차단은 `index.html`의
  `<meta name="robots" content="noindex, nofollow">`와 `robots.txt`(전체 Disallow)로 처리합니다.
- 이 대시보드에는 사업·주문·메일 관련 내용이 들어 있으므로 **주소를 널리 공유하지 마세요.**
  필요한 사람에게만 전달합니다.

## 확인 사항

- 카드 42개(지원사업 5 · 택배·스토어 18 · 메일·정산 6 · 타닥·생활 11 · SNS 2), 섹션 5개, 담당자 3명.
- 비밀번호·계좌번호·인증번호 같은 민감정보는 어떤 JSON에도 넣지 않습니다.
- 고객 실명·주문번호·연락처·이메일·상세주소는 원문 대신 마스킹해서 넣습니다(Public 저장소).
