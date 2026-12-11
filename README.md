# PoE2 1.0 Mobile Tree Planner

GitHub Pages용 정적 웹사이트. Node.js, 빌드, API 키 불필요.

## 배포

1. GitHub에서 새 Public 저장소 생성 (예: `poe2-tree-planner`).
2. ZIP을 풀고 파일들과 assets 폴더를 main 브랜치 루트에 업로드 후 커밋. index.html이 최상단에 있어야 합니다. .nojekyll도 포함하세요.
3. Settings → Pages → Source: Deploy from a branch → Branch: main → /(root) → Save.
4. Settings → Pages에 표시되는 주소로 접속 (예: `https://<계정명>.github.io/<저장소명>/`).

모든 경로는 상대경로입니다. GitHub Actions 설정 불필요.

## 로컬 테스트

프로젝트 폴더에서 `python -m http.server 8000` 실행 후 `http://localhost:8000/` 접속. 파일 직접 열기는 지원하지 않습니다.

## 구성

- index.html: UI
- style.css: 모바일 레이아웃
- app.js: 트리 및 기능
- data.json: 원본 GGG 1.0.0 데이터
- assets/: 공식 원본 리소스 (실제 사용: skills 및 skills-disabled)
- .nojekyll: 정적 파일 그대로 제공
- GGG-README.md: 원본 안내

## 제한

상단에서 클래스를 선택하세요. 탭: 할당/해제, 길게 누르기: 상세, 드래그/핀치: 이동/확대. 전직/마스터리 제외, 추정 레벨=포인트+1, 특수 조건 노드 일부 제한, 확실한 단일 수치만 합산. 템플릿은 브라우저 및 사이트 경로별 localStorage에 저장되며 서버 동기화 없음. 인터넷 첫 접속 필요, 오프라인 재접속 보장 없음.

원본: https://github.com/grindinggear/poe2-skilltree-export/releases/tag/1.0.0
원본 리소스의 이용 조건은 GGG 공식 개발자 문서를 참고하세요.
