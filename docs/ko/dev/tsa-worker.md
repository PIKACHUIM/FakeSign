# TSA Worker 개발

## 아키텍처

```
TSWorker/src/
├── index.ts              # Hono 라우트
├── types.ts              # 타입 정의
├── asn1/                 # ASN.1 DER 코덱
├── crypto/               # 키 가져오기 및 서명
├── timestamp/            # 응답 생성
└── pages/                # 홈 페이지 HTML
```

## 환경 변수

| 변수 | 필수 | 설명 |
|----------|----------|-------------|
| `TSA_CERT` | 예 | PEM 인증서 |
| `TSA_KEYS` | 예 | PEM 개인 키 |
| `TSA_TYPE` | 아니오 | 키 유형(기본값: RSA) |
| `TSA_FAKE` | 아니오 | 위조 시간 허용(기본값: false) |

## API

| 메서드 | 경로 | 설명 |
|--------|------|-------------|
| GET | `/` | 서비스 페이지 |
| GET | `/info` | 구성 JSON |
| POST | `/` | 타임스탬프(실제 시간) |
| POST | `/{datetime}` | 타임스탬프(사용자 지정 시간) |

## 로컬 개발

```bash
cd TSWorker && npm install && npm run dev
```
