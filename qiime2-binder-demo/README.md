# QIIME 2 Binder Demo (Beginner-Friendly)

이 저장소는 **완전 초보자**도 바로 따라 할 수 있게 만든 QIIME 2 실습 템플릿입니다.  
(작은 데이터로 **import → demux summarize** 까지 수행)

---

## 0) 준비물
- GitHub 계정 (없으면 https://github.com 에서 **Sign up**)
- 웹 브라우저 (Chrome 권장)

---

## 1) 이 ZIP을 GitHub에 올리기
1. 이 폴더(레포) 전체를 다운로드한 뒤 압축을 풉니다.
2. GitHub 로그인 → 오른쪽 상단 **+** 버튼 → **New repository** 클릭
3. **Repository name**에 `qiime2-binder-demo` 입력 → **Public** 선택 → **Create repository**
4. 새 리포 페이지에서 **"uploading an existing file"** 또는 **Add file → Upload files** 클릭
5. 압축 해제한 모든 파일을 드래그 앤 드롭 → 아래쪽 **Commit changes** 클릭

---

## 2) Binder로 실행하기
1. https://mybinder.org 접속
2. **GitHub repository URL**에 방금 만든 리포 주소를 붙여넣기 (예: `https://github.com/사용자명/qiime2-binder-demo`)
3. **Launch** 버튼 클릭 (첫 빌드는 5~10분 이상 걸릴 수 있음 → 이후 재실행은 훨씬 빨라집니다)
4. 뜨는 JupyterLab 화면에서 **`demo.ipynb`** 를 더블클릭

> 나중에는 아래 링크 형식으로 바로 접속할 수 있습니다:  
> `https://mybinder.org/v2/gh/<GitHub 사용자명>/qiime2-binder-demo/HEAD`

---

## 3) 노트북에서 실습하기
- 셀을 **위에서부터 순서대로** 실행하세요 (Shift+Enter).
- `!qiime info` 로 설치/버전 확인 후, **작은 예제 FASTQ**를 생성하고 **import → demux summarize** 를 수행합니다.
- 생성되는 `demux-single.qzv` 파일은 **QIIME 2 View**(https://view.qiime2.org)에서 열어보세요.

---

## 4) 문제 해결(FAQ)
- **빌드 실패**: `environment.yml` 의 qiime2 라벨을 `qiime2/label/r2024.2` 등으로 바꿔보세요.
- **세션 끊김**: Binder는 유휴 시간이 길면 끊길 수 있어요. 데이터는 작게 유지하고 자주 저장하세요.
- **큰 데이터**: 이 템플릿은 데모/수업용(소용량)입니다. 본격 실습은 VM + JupyterHub를 추천합니다.

© 2025 QIIME 2 Binder Demo
