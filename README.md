# 빅 스몰 (Big Small)

딜러와 한 명이 숫자 카드로 대결하고, 나머지 사람은 BIG/SMALL에 칩을 거는 2~9인 카드 베팅 게임입니다.
`index.html` 파일 하나로 동작합니다.

- **이 기기에서**: 한 기기를 번갈아 쓰거나 컴퓨터 상대(쉬움·보통·어려움)와 합니다. 설정 없이 바로 됩니다.
- **온라인 방**: 각자 자기 기기에서 접속합니다. 아래 Firebase 설정이 필요합니다.

## 1. GitHub Pages에 올리기

1. 저장소에 `index.html`과 이 `README.md`를 올립니다.
2. 저장소 **Settings → Pages**에서 Source를 `Deploy from a branch`, 브랜치를 `main` / `(root)`로 정하고 저장합니다.
3. 잠시 뒤 `https://<아이디>.github.io/<저장소이름>/` 주소로 열립니다.

## 2. Firebase 설정 (온라인 방을 쓸 때만)

### 2-1. 프로젝트와 데이터베이스 만들기
1. <https://console.firebase.google.com> 에서 **프로젝트 추가**를 누릅니다. Google 애널리틱스는 꺼도 됩니다.
2. 왼쪽 메뉴 **빌드 → Realtime Database → 데이터베이스 만들기**를 누릅니다.
   - 위치는 가까운 곳을 고릅니다(예: `asia-southeast1`).
   - 보안 규칙은 **잠금 모드**로 시작합니다. 아래 2-3에서 바꿉니다.

### 2-2. 웹 앱 등록하고 설정 값 복사
1. **프로젝트 설정(톱니바퀴) → 일반 → 내 앱**에서 웹 아이콘 `</>`을 눌러 앱을 등록합니다. Hosting은 체크하지 않아도 됩니다.
2. 화면에 나오는 `firebaseConfig` 객체를 복사합니다.
3. `index.html` 위쪽에서 다음 줄을 찾습니다.
   ```js
   window.FIREBASE_CONFIG = null;
   ```
   `null` 자리에 복사한 값을 붙여 넣습니다.
   ```js
   window.FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "my-bigsmall.firebaseapp.com",
     databaseURL: "https://my-bigsmall-default-rtdb.asia-southeast1.firebasedatabase.app",
     projectId: "my-bigsmall",
     appId: "1:...:web:..."
   };
   ```
   **`databaseURL`이 꼭 들어 있어야 합니다.** 복사한 값에 없다면 Realtime Database 화면 위쪽에 보이는 주소(`https://...firebasedatabase.app`)를 직접 넣으세요.

> Firebase 웹 설정 값은 비밀번호가 아니라서 공개 저장소에 올려도 괜찮습니다. 데이터 보호는 아래 보안 규칙이 맡습니다.

### 2-3. 보안 규칙
Realtime Database → **규칙** 탭에 아래 내용을 붙여 넣고 **게시**합니다.

```json
{
  "rules": {
    "rooms": {
      "$code": {
        ".read": true,
        ".write": true,
        ".validate": "!newData.exists() || (newData.hasChildren(['rev', 'data', 't']) && newData.child('data').isString() && newData.child('data').val().length < 100000)"
      }
    }
  }
}
```

- 게임 방(`rooms/방코드`)만 읽고 쓸 수 있고, 나머지 경로는 막힙니다.
- 로그인 없이 쓰는 방식이라 방 코드를 아는 사람은 누구나 그 방 데이터를 보고 바꿀 수 있습니다. 친구끼리 하는 용도로 생각해 주세요.
- 끝난 방 데이터는 자동으로 지워지지 않습니다. 가끔 콘솔의 데이터 탭에서 `rooms`를 지워 주면 됩니다. 무료 요금제(Spark) 한도 안에서 충분히 쓸 수 있습니다.

## 3. 온라인으로 하는 법

1. 방장이 **온라인 방 만들기**에서 인원과 자리마다 사람/컴퓨터를 정하고 **방 만들기**를 누릅니다.
2. 대기실에 나오는 **방 코드**나 **링크**를 친구에게 보냅니다.
3. 친구는 링크를 열거나 **온라인 방 참가**에 코드와 이름을 넣고 들어옵니다.
4. 사람 자리가 모두 차면 방장이 **게임 시작**을 누릅니다.

알아 둘 점
- 컴퓨터 자리는 방장 기기가 둡니다. 방장이 창을 닫으면 컴퓨터 차례에서 게임이 멈춥니다.
- 같은 브라우저 탭에서 새로고침하면 자기 자리로 돌아옵니다. 탭을 닫으면 게임 중인 방에는 다시 들어갈 수 없습니다.
- 숨긴 카드와 베팅은 화면에서는 가려지지만, 공유 데이터에는 들어 있습니다.

## 테스트용 모드

주소 끝에 `?net=local`을 붙이면 Firebase 없이 **같은 브라우저의 여러 탭끼리** 온라인 방을 흉내 낼 수 있습니다. 화면 확인용입니다.
