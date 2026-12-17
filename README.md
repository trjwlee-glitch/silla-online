# 신라 천년의 비밀 ONLINE
GitHub Pages 루트에 파일을 업로드합니다. 기존 독서 게임은 설정 없이 작동합니다. 온라인 기능은 HTTPS에서 Firebase 설정 후 작동합니다.

1. Firebase 프로젝트 생성, 웹 앱 등록. firebase-config.js의 config 값을 복사합니다.
2. Authentication에서 익명 로그인 활성화, Firestore 데이터베이스 생성.
3. Firestore Rules에 firestore.rules 내용을 게시합니다.
4. 콘솔에서 rooms 컬렉션에 추측하기 어려운 무작위 학급 코드(영문 숫자 16자 이상 권장)를 문서 ID로 생성하고 필드 active=true를 추가합니다. 코드는 학급 내부에서만 공유합니다.
5. 학생은 같은 코드와 별명으로 접속합니다. 개인 기기/브라우저마다 익명 ID가 다르므로 기기를 바꾸면 별도 기록이 됩니다. 학급 코드는 초대 비밀값이며 강력한 사용자 인증은 아닙니다. 실제 수업 전 학교 개인정보 정책 확인 및 테스트가 필요합니다.
6. 학급 목표는 24명×49미션입니다. online.js의 goal 값을 학급 인원에 맞게 수정하세요. Firebase 콘솔에서 학급별 members 기록을 확인/삭제할 수 있습니다. 학생의 문장과 그림은 기기에만 저장됩니다. 별도 교사 로그인/CSV 관리 화면은 미구현입니다. 독서 진도는 자기 확인 기반이며 서버에서 검증하지 않습니다.
7. GitHub Settings > Pages > Deploy from a branch > main / root. 생성된 URL을 QR로 변환하세요.
