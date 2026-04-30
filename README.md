# Halobacteriovorax · Marine Biocontrol Project

해양 포식성 박테리아(*Halobacteriovorax*)를 이용한 한국 해양 양식장 배출수의 항생제 내성 *Vibrio* 생물학적 처리 — World Water Challenge 2026 출품 연구 제안 프로젝트 오버뷰 사이트.

> Marine Predatory Bacteria as Biological Treatment for Reducing Antibiotic-Resistant *Vibrio* Contamination in Korean Marine Aquaculture Effluent Under Climate-Relevant Water Temperatures.

## 구성

- `index.html` — 단일 파일 정적 사이트. 의존성 없음. Google Fonts(Fraunces, IBM Plex, Noto)만 외부에서 로드.

## 섹션

1. **Problem** — 항생제 내성, flow-through 배출, 해수온 상승의 교차점
2. **The Predator** — *Halobacteriovorax*의 생리·생활사
3. **Novelty** — 3-layer 신규성 (Organism · Application · Climate)
4. **Methodology** — Phase 1–3 실험 설계
5. **Impact** — SDG 6 / 14 / 2 / 3 정렬 + 기대 결과
6. **Timeline** — KIWW 2026 11월 결선까지 역산 일정

## GitHub Pages로 배포하기

### 옵션 A · 웹 인터페이스 (가장 간단)

1. GitHub에서 새 repository 생성 → 이름은 `halobacteriovorax-wwch` 같이 자유롭게.
2. `Add file` → `Upload files` → `index.html`과 `README.md` 업로드 → `Commit`.
3. Repo의 `Settings` → 좌측 메뉴 `Pages`.
4. `Source` 항목에서 `Deploy from a branch` 선택, Branch는 `main` / 폴더는 `/ (root)` → `Save`.
5. 1–2분 후 `https://<your-username>.github.io/<repo-name>/` 에서 사이트가 라이브.

### 옵션 B · 터미널 (Git이 설치돼 있으면)

```bash
# 새 폴더 만들고 파일 두 개 넣기
mkdir halobacteriovorax-wwch && cd halobacteriovorax-wwch
# index.html, README.md를 이 폴더에 복사

git init
git add .
git commit -m "Initial commit — WWCH 2026 project overview"
git branch -M main
git remote add origin https://github.com/<your-username>/halobacteriovorax-wwch.git
git push -u origin main
```

그다음 위 옵션 A의 3–5단계대로 GitHub Pages 활성화.

### 사용자 페이지로 만들고 싶다면

Repo 이름을 `<your-username>.github.io`로 만들면 `https://<your-username>.github.io/` 루트 도메인에서 바로 접근됩니다.

## 커스터마이징 포인트

- **색상** — `<style>` 안 `:root` 블록에서 `--teal`(BALO/해결책), `--rust`(Vibrio/위협), `--bone`(배경) 변경.
- **타이포그래피** — `--serif`, `--sans`, `--mono` 변수로 일괄 교체 가능.
- **언어 비중** — 한국어 비중을 늘리려면 각 섹션의 `.section-kr` 클래스 단락을 확장하면 됩니다.
- **연구자 이름·소속** — Footer의 `ft-bottom` 영역에 추가.

## 라이선스

본 사이트의 코드는 자유 사용. 연구 내용 자체의 인용은 동봉된 BALO Research Report 참조.
