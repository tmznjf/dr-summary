# Dr. Summary - 멀티 유저 논문 관리 시스템

**AI 기반 의학 논문 관리 시스템 with 사용자별 독립 데이터**

---

## 🌐 접속 방법

### 일반 사용자
```
URL: https://tmznjf.github.io/dr-summary/
→ 이메일과 비밀번호로 로그인
→ 개인 논문 데이터 관리
```

### 관리자 (tmznjf@gmail.com)
```
URL: https://tmznjf.github.io/dr-summary/dr-summary.html?admin=true
→ 비밀번호 없이 바로 접속
→ 또는 로그인 페이지에서 "관리자 직접 접속" 클릭
```

---

## ✨ 주요 특징

✅ **사용자별 독립 데이터** - 각 사용자는 완전히 분리된 논문 라이브러리 보유  
✅ **보안 로그인** - SHA-256 해시 기반 비밀번호, 로그인 시도 제한  
✅ **관리자 특권** - 비밀번호 없이 직접 접속 가능  
✅ **논문 검색** - PubMed, Semantic Scholar, CrossRef 통합  
✅ **자동 분류** - 키워드 기반 카테고리 자동 분류  
✅ **한글 번역** - 영문 초록 자동 한글 번역  
✅ **데이터 관리** - 엑셀 내보내기/가져오기, RIS 파일 지원  

---

## 📋 기본 계정 (테스트용)

| 이메일 | 비밀번호 | 용도 |
|--------|----------|------|
| user1@catholic.ac.kr | password | 테스트 계정 1 |
| user2@catholic.ac.kr | password | 테스트 계정 2 |
| researcher@catholic.ac.kr | password | 연구원 계정 |

**⚠️ 배포 후 반드시 삭제하거나 비밀번호를 변경하세요!**

---

## ➕ 새 사용자 추가하기

### 1. user-manager.html 열기
브라우저에서 `user-manager.html` 파일 실행

### 2. 사용자 정보 입력
- 이름: 김철수
- 이메일: doctor.kim@catholic.ac.kr
- 사용자 ID: doctor_kim (영문, 숫자, 언더스코어만)
- 비밀번호: ********

### 3. "사용자 코드 생성" 클릭
자동으로 코드가 생성됩니다.

### 4. index.html에 추가
```javascript
const USERS = [
    // 기존 사용자들...
    
    // 새 사용자 (생성된 코드 붙여넣기)
    {
        email: "doctor.kim@catholic.ac.kr",
        passwordHash: "abc123...",
        name: "김 선생님",
        userId: "doctor_kim"
    },
];
```

### 5. 커밋 & 배포
GitHub에 커밋 → 2-3분 후 반영

---

## 🚀 GitHub Pages 배포

### STEP 1: Repository 생성
```
1. https://github.com/tmznjf/dr-summary 생성
2. Public으로 설정
```

### STEP 2: 파일 업로드
```
✅ index.html (로그인 페이지)
✅ dr-summary.html (메인 앱)
✅ user-manager.html (사용자 관리)
✅ README.md (설명서)
```

### STEP 3: GitHub Pages 활성화
```
Settings → Pages → Deploy from main → Save
```

### STEP 4: 접속 테스트
```
URL: https://tmznjf.github.io/dr-summary/
관리자: https://tmznjf.github.io/dr-summary/dr-summary.html?admin=true
```

---

## 💾 데이터 저장 구조

```
localStorage에 사용자별 독립 저장:

dr_summary_papers_user1 → 사용자1의 논문
dr_summary_papers_user2 → 사용자2의 논문
dr_summary_papers_admin → 관리자의 논문
dr_summary_categories_user1 → 사용자1의 카테고리
...

→ 다른 사용자 데이터 접근 불가
→ 서버 전송 없음 (완전 로컬)
```

---

## 🔐 보안 기능

✅ **비밀번호 해시** - SHA-256 암호화  
✅ **로그인 제한** - 5회 실패 시 10분 차단  
✅ **세션 관리** - 브라우저 세션 기반 인증  
✅ **관리자 우회** - 특별 URL로 직접 접속  

---

## 🆘 FAQ

**Q: 다른 사용자 데이터를 볼 수 있나요?**  
A: 불가능합니다. 각 사용자 데이터는 완전히 독립적입니다.

**Q: 관리자 비밀번호는?**  
A: 관리자는 비밀번호가 필요 없습니다. 특별 URL로 직접 접속합니다.

**Q: 데이터가 사라졌어요!**  
A: 다른 계정으로 로그인했거나, 브라우저 데이터를 삭제했을 수 있습니다. 올바른 계정으로 로그인하세요.

**Q: 비밀번호를 잊어버렸어요!**  
A: 관리자가 index.html에서 비밀번호를 재설정할 수 있습니다.

---

## 📧 지원

**개발자:** 한지원  
**이메일:** tmznjf@catholic.ac.kr | tmznjf@gmail.com  
**소속:** 가톨릭대학교 서울성모병원 소화기내과  

---

## 📝 라이선스

© 2025 Ji Won Han, The Catholic University of Korea  
**무단 재배포 금지** - 개인적/학술적 용도로만 사용 가능

---

## 🎉 버전 정보

**v1.0 (2025-02-01)**
- 멀티 유저 시스템 구현
- 사용자별 독립 데이터
- 관리자 직접 접속
- SHA-256 비밀번호 보안
- 로그인/로그아웃 기능

**행복한 연구 되세요!** 🔬✨
