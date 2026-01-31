# GitHub Pages 배포 가이드

## 🚀 빠른 배포 (5분)

### STEP 1: GitHub Repository 생성

1. https://github.com 접속 및 로그인
2. 오른쪽 상단 "+" 클릭 → "New repository"
3. 설정:
   ```
   Repository name: dr-summary
   Description: (선택) AI Literature Manager
   Visibility: Public ✓
   ```
4. "Create repository" 클릭

---

### STEP 2: 파일 업로드

**업로드할 파일 (4개):**
```
✅ index.html (로그인 페이지)
✅ dr-summary.html (메인 앱)
✅ user-manager.html (사용자 관리)
✅ README.md (설명서)
```

**업로드 방법:**
1. Repository 페이지에서 "uploading an existing file" 링크 클릭
2. 4개 파일을 모두 드래그하여 업로드
3. 하단 "Commit changes" 클릭

---

### STEP 3: GitHub Pages 활성화

1. Repository 페이지 상단 "Settings" 탭 클릭
2. 왼쪽 메뉴에서 "Pages" 클릭
3. 설정:
   ```
   Source: Deploy from a branch
   Branch: main (또는 master)
   Folder: / (root)
   ```
4. "Save" 클릭
5. **2-3분 대기** (중요!)

---

### STEP 4: URL 확인

**페이지 상단에 URL이 표시됩니다:**
```
✅ Your site is live at https://tmznjf.github.io/dr-summary/
```

이 URL을 북마크하세요!

---

## 🔗 접속 URL

### 일반 사용자
```
https://tmznjf.github.io/dr-summary/
```

### 관리자 직접 접속
```
https://tmznjf.github.io/dr-summary/dr-summary.html?admin=true
```

---

## ⚠️ 문제 해결

### 404 에러가 나요!

**원인 1: 아직 배포 중**
- 2-3분 대기 후 다시 시도
- 최대 10분까지 소요될 수 있음

**원인 2: GitHub Pages 미활성화**
- Settings → Pages에서 활성화 확인
- Source가 "main" 또는 "master"로 설정되었는지 확인

**원인 3: 파일 이름 오류**
- 파일 이름이 정확한지 확인
- `dr-summary.html` (하이픈, 소문자)
- `index.html` (소문자)

**원인 4: Repository가 Private**
- Repository가 Public인지 확인
- Private이면 GitHub Pro 필요

---

## ✅ 체크리스트

배포 전:
- [ ] Repository 생성 완료
- [ ] 4개 파일 업로드 완료
- [ ] GitHub Pages 활성화 완료
- [ ] 2-3분 대기 완료

배포 후:
- [ ] 일반 URL 접속 테스트
- [ ] 관리자 URL 접속 테스트
- [ ] 로그인 테스트
- [ ] 논문 검색 테스트

---

## 🎯 완료!

**접속 주소:**
- 메인: https://tmznjf.github.io/dr-summary/
- 관리자: https://tmznjf.github.io/dr-summary/dr-summary.html?admin=true

**다음 단계:**
1. 테스트 계정으로 로그인
2. 기능 확인
3. 테스트 계정 삭제/변경
4. 실제 사용자 추가
5. 팀원들에게 URL 공유!

**행복한 연구 되세요!** 🔬✨
