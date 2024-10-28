Welcome to the HEARUS-REACT-FRONTEND wiki!

- [프론트엔드 기능명세서](https://github.com/TEAM-Hearus/HEARUS-REACT-FRONTEND/wiki/%ED%94%84%EB%A1%A0%ED%8A%B8%EC%97%94%EB%93%9C-%EA%B8%B0%EB%8A%A5%EB%AA%85%EC%84%B8%EC%84%9C)
- 프론트엔드 노션 기능명세서 링크 : <a href="https://www.notion.so/SW-A715-Hearus-121d9c73aa30809c85c7dcfa692c823c?pvs=4">https://www.notion.so/SW-A715-Hearus-121d9c73aa30809c85c7dcfa692c823c?pvs=4</a>

## 소스 아카이브
```
src/
│
├── assets/
│   ├── images/ # svg, gif, png 등 이미지
│   └── fonts/ # 폰트(Pretendard)
│
├── components/ # 아토믹 디자인 시스템 차용
│   ├── atoms/ 
|   ├── molecules/
|   ├── organisms/
│   └── templates/
│
├── hooks/ # 커스텀 훅
│
├── pages/ # 라우터로 나뉘는 페이지 컴포넌트
│
├── apis/ # API fetch 함수
│
├── store/ # 전역 상태관리
│
├── styles/
│   ├── colors.scss # 공통 색상 변수
│   └── fonts.scss # 공통 폰트 스타일 변수
│
├── utils/ # 유틸 함수
|
├── constants/ # 상수
│
├── App.tsx
└── main.tsx
```


## 설치 및 실행
1. 레포지토리 clone
   ```
   git clone https://github.com/TEAM-Hearus/HEARUS-REACT-FRONTEND
   ```

2. 프로젝트 디렉토리로 이동
   ```
   cd HEARUS-REACT-FRONTEND
   ```

3. npm 패키지 다운로드
   ```
   npm install
   ```

4. 애플리케이션 실행
   ```
   npm run dev
   ```

## 🤝 기여하기

Hearus의 발전에 기여해 주셔서 감사합니다!
</br>
우리는 모든 형태의 기여를 환영합니다.

1. Issue 생성: 버그 리포트, 기능 제안, 또는 질문
2. Pull Request: 코드 개선, 문서화, 또는 새로운 기능 구현
3. Code Review: 다른 기여자의 PR을 리뷰하고 피드백 제공
4. Documentation: README, 위키, 또는 코드 주석 개선

자세한 기여 가이드라인은 [CONTRIBUTING.md](https://github.com/TEAM-Hearus/.github/blob/main/CONTRIBUTING.md)를 참조해 주세요.</br>
또한 프로젝트에 대한 문의사항이 있으시다면 [ISSUE](https://github.com/TEAM-Hearus/.github/tree/main/ISSUE_TEMPLATE)를 생성해 주세요.

## 주요 기여자
| FE | FE | Designer |
|--|--|--|
|[김나연](https://github.com/Nangniya) |[고은비](https://github.com/koeunbeee)|장연우|