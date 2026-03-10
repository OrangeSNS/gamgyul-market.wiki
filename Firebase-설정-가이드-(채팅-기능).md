# Firebase 실시간 채팅 — 설정 및 구조 가이드

## 목차

1. [왜 Firebase를 선택했나](#왜-firebase를-선택했나)
2. [왜 Anonymous Auth를 선택했나](#왜-anonymous-auth를-선택했나)
3. [데이터 구조](#데이터-구조)
4. [파일 구조](#파일-구조)
5. [로컬 환경 설정](#로컬-환경-설정)
6. [Firebase 콘솔 초기 설정](#firebase-콘솔-초기-설정)
7. [Netlify 배포 환경 설정](#netlify-배포-환경-설정)
8. [보안 규칙 (Firestore Rules)](#보안-규칙-firestore-rules)
9. [MVP 보안 한계 및 운영 전환 방법](#mvp-보안-한계-및-운영-전환-방법)

---

## 왜 Firebase를 선택했나

현재 프로젝트의 백엔드 API(`dev.wenivops.co.kr`)는 실시간 통신을 지원하지 않는다.
1:1 채팅의 핵심 요구사항인 **실시간 메시지 반영**을 위해 별도의 실시간 인프라가 필요했고, 아래 세 가지 선택지를 검토했다.

| 방식 | 장점 | 단점 |
|------|------|------|
| WebSocket (직접 구현) | 완전한 커스텀 가능 | 별도 서버 필요, 인프라 비용 발생 |
| Supabase Realtime | PostgreSQL 기반, SQL 친숙 | Firebase 대비 레퍼런스 적음 |
| **Firebase Firestore** | **`onSnapshot`으로 실시간 구독, 서버리스, 무료 티어 충분** | 벤더 종속 |

**Firebase Firestore를 선택한 이유:**
- 별도 서버 없이 프론트엔드 단독으로 실시간 채팅 구현 가능
- `onSnapshot`으로 Firestore 문서 변경을 실시간 구독 → 폴링 없이 즉시 반영
- 무료 티어(Spark Plan)에서 MVP 수준 트래픽 충분히 커버
- 기존 REST API 서버를 건드리지 않고 독립적으로 추가 가능

---

## 왜 Anonymous Auth를 선택했나

Firestore Rules에서 `request.auth != null` 조건으로 인증된 사용자만 읽기/쓰기를 허용한다.
이를 위해 Firebase 자체 인증이 필요한데, 두 가지 방식을 검토했다.

| 방식 | 설명 | 선택 여부 |
|------|------|-----------|
| **Anonymous Auth** | Firebase가 자동으로 익명 UID 발급, 구현 단순 | **MVP 채택** |
| Custom Token Auth | 서버에서 gamgyul `accountname` 기반으로 토큰 발급 | 운영 전환 시 채택 |

**Anonymous Auth를 선택한 이유:**
- 기존 gamgyul 인증(JWT 토큰)과 Firebase 인증을 연결하는 서버 작업 없이 빠르게 구현 가능
- MVP 단계에서 실시간 채팅 동작 검증이 우선
- Rules로 최소한의 접근 제어는 유지됨

> ⚠️ 보안 한계: 익명 사용자는 누구든 Firebase에 인증 가능하므로, Firestore 데이터에 대한 완전한 접근 제어가 되지 않는다. [운영 전환 방법](#mvp-보안-한계-및-운영-전환-방법) 참고.

---

## 데이터 구조

```
Firestore
└── chats/{chatId}                      # 채팅방 문서
│     chatId = [accountA, accountB].sort().join('__')
│     ├── type: "direct"
│     ├── participants: [accountA, accountB]
│     ├── participantProfiles: { accountA: {...}, accountB: {...} }
│     ├── lastMessage: string
│     ├── lastMessageAt: Timestamp | null
│     ├── createdAt: Timestamp
│     └── updatedAt: Timestamp
│
└── chats/{chatId}/messages/{messageId} # 메시지 서브컬렉션
      ├── chatId: string
      ├── senderAccountName: string
      ├── text: string
      ├── type: "text"
      ├── createdAt: Timestamp
      └── readBy: string[]
```

**chatId 생성 규칙:** 두 유저의 `accountname`을 알파벳순 정렬 후 `__`로 연결
```ts
// 예: userA와 userB → "userA__userB" (순서 무관하게 항상 동일)
buildChatId('userB', 'userA') // → "userA__userB"
```

---

## 파일 구조

```
src/
  shared/
    firebase/
      firebase.ts       # Firebase 앱 초기화, db/auth 인스턴스 export
      auth.ts           # ensureFirebaseSession() - 익명 로그인 보장
      firestore.ts      # Firestore CRUD 헬퍼 (채팅방 생성, 메시지 전송/구독)
    utils/
      formatChatTime.ts # Timestamp → "오전 11:30" / "어제" / "M월 D일"
  features/
    chat/
      types/
        chat.types.ts   # DirectChat, ChatMessage, ChatListItemVM 등 타입
      utils/
        buildChatId.ts          # chatId 생성
        mapFollowingToChatList.ts # 팔로잉 목록 → 채팅 목록 정렬
      hooks/
        useChatList.ts    # 채팅 목록 데이터 (팔로잉 + Firestore 조회)
        useChatRoom.ts    # 채팅방 실시간 메시지 구독
        useSendMessage.ts # 메시지 전송
      pages/
        ChatListPage.tsx  # /chat
        ChatRoomPage.tsx  # /chat/:targetAccountName
firestore.rules           # Firestore 보안 규칙
```

---

## 로컬 환경 설정

```bash
# 1. 저장소 클론 후 의존성 설치
npm install

# 2. 환경변수 파일 생성
cp .env.example .env
```

`.env` 파일에 Firebase 값 입력:

```env
VITE_API_BASE_URL=https://dev.wenivops.co.kr/services/mandarin
VITE_AI_API_URL=https://dev.wenivops.co.kr/services/openai-api
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project.firebasestorage.app
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
```

> Firebase 값은 팀 채널에서 공유된 값을 사용하거나, Firebase 콘솔에서 직접 확인

```bash
# 3. 개발 서버 실행
npm run dev
```

---

## Firebase 콘솔 초기 설정

> 이미 설정된 프로젝트를 사용하는 팀원이라면 이 섹션은 건너뛰어도 됩니다.

### 1단계: Firebase 프로젝트 생성
1. [Firebase 콘솔](https://console.firebase.google.com) 접속
2. "프로젝트 추가" → 프로젝트 이름 입력
3. Google Analytics 선택사항 (무관)

### 2단계: Firestore Database 활성화
1. 좌측 메뉴 "빌드 > Firestore Database" 클릭
2. "데이터베이스 만들기" 클릭
3. **위치: `asia-northeast3 (서울)`** 선택
4. **"테스트 모드로 시작"** 선택
5. 생성 완료

### 3단계: Anonymous Auth 활성화
1. 좌측 메뉴 "빌드 > Authentication" 클릭
2. "Sign-in method" 탭
3. "익명(Anonymous)" → **사용 설정 토글 ON**
4. 저장

### 4단계: 앱 등록 및 config 복사
1. 프로젝트 설정(⚙️) → "일반" 탭
2. "내 앱" 섹션 → `</>` (웹) 클릭
3. 앱 닉네임 입력 후 등록
4. SDK 구성 값 복사 → `.env`에 붙여넣기

---

## Netlify 배포 환경 설정

Netlify에 배포된 앱에서도 채팅이 동작하려면 환경변수를 등록해야 한다.

**Netlify Dashboard → Site Settings → Environment Variables**에서 아래 6개 추가:

| 키 | 값 |
|----|----|
| `VITE_FIREBASE_API_KEY` | Firebase 콘솔에서 복사 |
| `VITE_FIREBASE_AUTH_DOMAIN` | Firebase 콘솔에서 복사 |
| `VITE_FIREBASE_PROJECT_ID` | Firebase 콘솔에서 복사 |
| `VITE_FIREBASE_STORAGE_BUCKET` | Firebase 콘솔에서 복사 |
| `VITE_FIREBASE_MESSAGING_SENDER_ID` | Firebase 콘솔에서 복사 |
| `VITE_FIREBASE_APP_ID` | Firebase 콘솔에서 복사 |

환경변수 추가 후 **재배포** 필요.

---

## 보안 규칙 (Firestore Rules)

`firestore.rules` 파일을 Firebase 콘솔에서 적용해야 한다.

**Firebase 콘솔 → Firestore Database → 규칙 탭**에서 아래 내용 붙여넣기 후 게시:

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /chats/{chatId} {
      allow read, write: if request.auth != null;
    }
    match /chats/{chatId}/messages/{messageId} {
      allow read, write: if request.auth != null;
    }
  }
}
```

---

## MVP 보안 한계 및 운영 전환 방법

### 현재 한계
Anonymous Auth는 누구든 Firebase에서 익명 UID를 발급받을 수 있다.
즉, 앱을 통하지 않고 Firebase SDK를 직접 사용하면 Firestore 데이터에 접근 가능하다.

### 운영 수준 전환 방법 (Custom Token Auth)

1. **서버 측**: gamgyul 로그인 성공 시 서버에서 `accountname`을 claim으로 담은 Firebase Custom Token 발급
2. **클라이언트 측**: `signInAnonymously()` 대신 `signInWithCustomToken(token)` 사용
3. **Rules 강화**: `request.auth.token.accountName`으로 participants 검증

```js
// 강화된 Rules 예시
match /chats/{chatId} {
  allow read, write: if request.auth != null
    && request.auth.token.accountName in resource.data.participants;
}
```

현재 코드에서 변경이 필요한 곳은 `src/shared/firebase/auth.ts` 한 곳뿐이다.
