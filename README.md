# 밍티의 AI 교실

밍티와 함께하는 Orange3 인공지능 수업 학습지 모음입니다.

- 첫 화면: https://gus-wn.github.io/orange3_mintea/

## 학습지

1. **개인에 관한 신상정보로 소득 정도를 예측할 수 있을까?** (`worksheet.html`)
   Kaggle「Korea Income and Welfare」데이터를 Orange3로 탐색하고 회귀 모델(Linear Regression, kNN, Random Forest)로 소득을 예측합니다.
   빈칸·선택 문항 자동 채점, 서술형 문항, PDF 내려받기를 지원합니다.

2. **태아의 건강 상태를 미리 알 수 있을까?** (`worksheet2.html`)
   Kaggle「Fetal Health Classification」데이터로 태아 건강 상태(정상·주의·나쁨)를 분류합니다. Distributions, Scatter Plot, Rank, 분류 모델 5가지, Confusion Matrix를 다룹니다.

3. **나만의 데이터로 인공지능 모델 만들기** (`worksheet3.html`, 수행평가 보고서)
   학생이 캐글 데이터를 골라 Orange3로 분석한 과정을 정리해 PDF로 제출합니다. 공개 여부는 `config.json`의 `published.worksheet3`로 정하며, 선생님 화면의 공개 버튼으로 바꿉니다.

4. **『도덕적인 AI』 찬반 토론** (선생님 전용 `debate.html`, 학생용 투표함 `vote.html`)
   Padlet 독서토론에서 고른 주제 4개(안전·프라이버시·공정성·책임)의 찬반 논거와 1:1 토론 순서 타이머입니다. 학생은 `vote.html`에서 원하는 주제·입장을 투표하고, 결과는 구글 시트(`apps-script/vote.gs`)에 쌓입니다. 학생 첫 화면의 '토론' 칸(수행 아래)은 늘 보이고, 투표를 받을지는 `config.json`의 `published.vote`, 시트 주소는 `voteUrl`로 정하며 선생님 화면에서 바꿉니다. 논제 문장을 고치면 `debate.html`과 `vote.html` 두 곳을 함께 고쳐야 합니다(학생 화면에 논거가 새지 않도록 따로 둠).

5. **객체 탐지 프로젝트 · Roboflow** (`roboflow0.html`, `worksheet4.html`~`worksheet7.html`)
   0번 Roboflow 가입·둘러보기 → 1번 직캠 AI 데이터 만들기(객체 탐지 모델의 원리, 선생님 시연, Annotation, Train/Valid/Test) → 2번 내 손으로 직캠 AI 만들기(연수 교재 순서: 프레임 뽑기, Label Myself, 70·20·10, YOLOv11 Fast, 시험) → 3번 그룹 직캠 AI(학생이 고른 공식 무대 영상의 유튜브 링크를 Roboflow에 바로 넣기, 여러 멤버 클래스, 데이터 균형, Confusion Matrix, 내 멤버만 따라가는 에이전트). 1~3번은 맨 위 읽기 자료와 맨 아래 읽기 확인 퀴즈가 있습니다. 심화 4번 `worksheet7.html`(과적합, 신뢰도 기준, Precision·Recall)은 `config.json`의 `published.worksheet7`로 숨기거나 공개하며, 선생님 화면의 공개 버튼으로 바꿉니다. 파란 모눈종이 디자인으로 Orange3 학습지와 구분합니다.
   학습지의 영상 내려받기 버튼은 `config.json`의 `videos.train`(2번, 학습용 뮤직비디오), `videos.test`(2번, 10초 시험용 영상 가벼운 버전), `videos.testFull`(원본 화질)에 넣은 주소로 연결됩니다. 구글 드라이브 공유 링크를 넣으면 바로 받기 주소로 바뀌며, 비워 두면 '선생님이 링크를 준비 중이에요'가 뜹니다. 영상은 저작권 때문에 저장소에 올리지 않고, 학교 계정에만 공유한 드라이브에 둡니다.

## 파일

- `index.html` 첫 화면 (학습지 목록)
- `worksheet.html` 학습지 1
- `teacher.html` 선생님 화면, `editor.html` 학습지 편집기, `key.html` 예시 답안 보기·고치기 (답안 내용은 `answers/`)
- `lesson.html` 교사용 수업 자료 (첫 화면에는 연결하지 않음)
- `img/` 오렌지3·캐글 화면 캡처, 밍티 도트 이미지
- `fonts/` 갈무리11 (SIL Open Font License 1.1, https://galmuri.quiple.dev)

밍티 캐릭터 © gus-wn

### 글꼴 라이선스
- `fonts/BMKkubulim.woff2` 꾸불림체 (배달의민족 무료 글꼴, KS X 1001 한글 2,350자 등으로 줄인 웹용 파일). 영리·비영리 목적으로 자유롭게 사용·수정할 수 있으며 글꼴 파일 자체의 유상 판매는 금지됩니다. https://www.woowahan.com/fonts
- `fonts/ChosunilboMyungjo.woff` 조선일보명조
