# 웹사이트 편집 가이드

이 사이트는 별도 빌드 과정 없이 GitHub Pages에서 사용하는 HTML/CSS 기반 정적 사이트입니다. 글은 HTML의 제목과 본문 부분만 변경하면 됩니다.

## 이미 만들어 둔 글 작성 페이지

아래 파일은 제목과 디자인만 있고 본문은 Coming soon 상태입니다. GitHub main 브랜치에서 파일을 열고 연필 아이콘을 누른 다음, id="article-content"인 div 안의 Coming soon 문단을 실제 본문으로 교체하세요. HTML 주석에는 작성 예시가 있습니다.

- [Microneedle-based drug delivery](project-microneedle-drug-delivery.html)
- [Virus-inspired Drug Delivery System](project-virus-inspired-drug-delivery-system.html)
- [History of Drug delivery](note-history-of-drug-delivery.html)
- [About Immunotherapy for cancer](note-about-immunotherapy-for-cancer.html)
- [Using Trogocytosis for drug delivery](note-using-trogocytosis-for-drug-delivery.html)
- [Laponite](note-laponite.html)
- [Coacervates: Liquid Condensates](note-coacervates-liquid-condensates.html)

작성 후 research.html 또는 study-notes.html의 해당 카드에서 Coming soon 표시를 지우고 원한다면 한 줄 요약을 추가하세요. 기존 microneedle-drug-delivery.html은 Study Notes 글이며, project-microneedle-drug-delivery.html은 별개의 Research Project입니다.

## 기본 파일
- index.html: 메인 화면, 자기소개, 연구 분야, 최근 글
- about.html: 프로필, 학력, 연구 경험
- research.html: 연구 관심 분야 및 프로젝트 카드
- study-notes.html: 공부 주제와 글 목록
- microneedle-drug-delivery.html: 기존 공부 글
- style.css: 모든 페이지의 공통 디자인, 반응형 레이아웃
- visual-*.svg: 자체 제작한 개념적 과학 그래픽 (실험 이미지 아님)

## 새 연구 프로젝트
1. GitHub에서 project-template.html.txt의 내용을 복사합니다.
2. Add file → Create new file에서 project-my-topic.html을 생성하고 붙여넣습니다.
3. title, h1, 소개 문장, Research question, Design rationale, Methods, Key findings, My contribution 등을 수정합니다.
4. research.html의 id="projects"인 div 안에 아래 카드 코드를 추가합니다. 경로 및 텍스트를 실제 내용으로 수정하세요.

```html
<article class="feature-card">
  <div class="art"><img src="/visual-network.svg" alt="Conceptual network illustration"></div>
  <div class="card-copy">
    <p class="eyebrow">2026 · Research project</p>
    <h3>Project title</h3>
    <p>One-sentence summary.</p>
    <a class="text-link" href="/project-my-topic.html">View project ↗</a>
  </div>
</article>
```

프로젝트 등록 후 카드에 제목과 링크를 추가하세요.

## Study Notes 작성
note-template.html.txt를 새 .html 파일로 복사합니다. study-notes.html의 기존 note-card 블록을 복사해 새 제목, 링크와 요약을 수정합니다. index.html의 Recent notes도 원하는 경우 같은 방식으로 업데이트합니다.

## 이미지 추가
images/ 폴더에 파일을 올린 후 본문에 <img src="/images/my-figure.png" alt="Figure description">을 넣습니다. 직접 작성했거나 공개 가능한 이미지 및 연구 결과만 사용합니다.

## HTML 기본 문법
- <h2>소제목</h2>
- <p>본문</p>
- <strong>강조</strong>
- <a href="https://example.com">링크</a>

GitHub에서 파일을 열고 연필 버튼으로 수정한 뒤 Commit changes를 누르면 됩니다. main으로 배포하는 설정이라면 Pages가 자동 업데이트됩니다. Actions 탭에서 상태를 확인하세요.