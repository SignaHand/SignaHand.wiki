## 0724

개발 환경 설정

- node -v20

- react -v18

- 싸인 기능은 ts로 가능하면 react만 사용

  ts로 안되면 python(flask) 사용

역할 분배

- 박지선 - 싸인 모션 기능 개발

- 김민수 - pdf viewer 개발

- 양성원 - 전체적인 web 개발

구현 기능 정리

1. pdf 업로드

2. 전자 서명

   - 서명하기 : 손바닥
   - 서명 : 검지손가락
   - 서명 완료 : 주먹

   → 드래그 앤 드롭으로 서명 위치 이동

3. 추출

다음 회의 일정 결정

다음 회의까지 해야할 것

각자 맡은 역할에 대한 이슈 생성

회의 전 todo, doing, done 정리해서 올 것

회의는 매일 오후 11시

## 0725

개발환경 변동

- node v20 -> v18

## 0726

김민수

- done

  - PDF 다운로드 기능 진행 중

    리액트 PDF 한글 글꼴 깨짐 이슈 → 우선순위 기능으로 둬야 할까? 굳이?

- doing

  - 리액트로 PDF 다운로드 하기

- todo

  - 리액트 문법 공부PDF 다운로드 기능 진행(사인 완료 한 PDF 문서를 다운로드 할 수 있게..)

박지선

- done
  - TS 공부
- doing
  - mediapipe에서 제공하는 웹용 typescript 코드 참고하면서 react에서 손 랜드마크 감지 구현
- todo
  - react에서 손 랜드마크 감지 구현

양성원

- done
  - 프로젝트 세팅 커밋
- doing, todo
  - 기본 메인페이지 개발
- share
  - 브랜치 이름: issue-번호-내용
  - tailwindcss 적용 예정
  - module install -> npm

신현규

- done
  - 기존 readme 삭제
  - 새로운 readme 업로드 후 커밋
  - ui/ux 수정 후 레이아웃 완성
  - 피그마 링크 업로드
- doing
  - ui/ux 디자인
- todo
  - readme 템플릿에 맞춰서 작성

## 0727

김민수

- done

  - 

- doing

  - 리엑트 문법 공부 - 틱택토

- todo

  - https://react.dev/learn/tutorial-tic-tac-toe

박지선

- done
  - 웹캠을 통한 Hands Landmarks 감지
- doing
  - 웹캠을 통한 Hands Landmarks 감지
- todo
  - RangeError: WebAssembly.instantiate(): Out of memory 해결

양성원

- done
  - 메인페이지 틀 개발 완료
  - pdf 작업 페이지 생성 및 라우팅 완료
- doing
  - pdf 작업 페이지 개발

- todo
  - pdf 작업 페이지 개발
- share
  - tailwindcss 적용함
  - daisyui 적용함

신현규

- done
  - ui/ux 디자인
- doing
  - ui/ux 디자인
- todo
  - readme 템플릿에 맞춰서 작성

## 0729

김민수

- done
  - 컴포넌트 내 함수 호출에 관한 내용.. (계속 반복해서 문법 정리 중)
- doing
  - 리액트 문법 공부(틱택토)2
- todo
  - https://react.dev/learn/tutorial-tic-tac-toe
- share

박지선

- done
  - 손 랜드마크 인식&표시
- doing
  - 리액트 canvas 사용법 서치랜드마크 좌표 이용해 그리기 구현
- to do
  - 랜드마크 좌표 이용해 그리기 구현

신현규

- done
- doing
  - UI/UX 앱 레이아웃 디자인 수정
  - UI/UX 앱 페이지 디자인
- to do
  - 커밋룰 작성하기
  - gitflow 전략 구체화하기
  - 레이블 정리하기
  - 이슈 템플릿 작성하기
  - PR 템플릿 작성하기
  - 브랜치 보호 규칙 작성하기

양성원

- done
  - pdf 작업 페이지 개발
- doing
  - pdf 작업 페이지 개발

- todo
  - pdf 작업 페이지 개발
  
- share

notice

- dev 브랜치 생성 후 모두가 dev브랜치로 커밋 푸시
  - dev 브랜치 담당자가 main브랜치로 커밋 푸시
- Git flow 전략
  - Labels 
    - 7/31 결정
  - Issue template 작성
    - 7/31 결정
  - PR template
    - 7/31 결정
  - Commit rule
    - 7/31 결정
- 7/31까지 git flow 전략 자료조사

## 0731

김민수

- done

- doing
  - https://www.youtube.com/watch?v=-27WScuoKQs&t=734

- todo
  - 깃헙, 리엑트 정리(마무리)

- share

박지선

- done
  - 손 동작 그리기 기능검지 손가락 랜드마크만 표시

- doing
  - 손 이동 기능

- to do
  - 그리기 모드, 이동 모드 구분

- share

양성원

- done
- doing
  - figma 보면서 main page 수정중
- todo
  - figma 보면서 main page 마무리

- share
  - 역할 분배


신현규

- done
  - 피그마 레이아웃 디자인 완성

- Doing

  -  [커밋룰 작성하기](https://www.notion.so/d8ef964dcfe0431d960d86c564238b94?pvs=21)

  - 레이블 정리하기

  - [이슈 템플릿 작성하기](https://www.notion.so/b6f5b9f56830452682abdedc93d2a908?pvs=21)

  - PR 템플릿 작성하기

  - 브랜치 보호 규칙 작성하기

- Todo

  - UI/UX 웹 페이지 디자인

## 0801

김민수

- done

  - [깃허브 브랜치 개념](https://www.youtube.com/watch?v=-27WScuoKQs&t=734)

- doing

  - [리액트 틱택톡](https://react.dev/learn/tutorial-tic-tac-toe)컴포넌트 호출 순서(부모, 자식)상태 변경 후 컴포넌트 다시 렌더링…기초 데이터 변경보다 복사본을 사용해 불변성 지키기컴포넌트가 데이터의 변경 여부를 비교할 때의 유용성재사용 가능성깃허브 이슈 확인

- todo

  - [리액트 틱택톡](https://react.dev/learn/tutorial-tic-tac-toe) 끝내기Adding time travelShowing the past movesPicking a keyFinal cleanup

- share

  1. SquareClick={handleClick(0)}

  2. onSquareClick = {() ⇒ handleClick(0)}

  - 2번을 사용하는 이유는 컴포넌트를 다시 렌더링할 시점을 선택할 수 있도록 하기 위해..?

박지선

- done
- doing
  - 그리기, 이동 모드 구현
    - useCallback 의존성 배열에 의한 state 누적 문제 해결

- todo
  - 그리기, 이동 모드 구현

- share

양성원

- done
  - issue 역할 재분배 완료

- doing
  - pdf 불러오기

- todo
  - pdf 보여주기

- share
  - issue template 먼저 작성할 것


신현규

- done
  - 커밋룰 작성하기
  - 레이블 추가하기
  - 이슈 템플릿 추가하기

- doing
  - UI/UX 웹 페이지 디자인

- todo
- share

## 0803

김민수

- done
  - Adding time travel
  - Showing the past moves
  - Picking a key
  - Implementing time travel
  - Final cleanup

- doing
    - [리액트 훅](https://www.youtube.com/watch?v=kyodvzc5GHU)
    - 깃허브 pull 후 테스트 실행 + 코드 오류 확인
- todo
    - 메인 페이지 레이아웃 +
- share

박지선

- done
  - mode 변경 기능 구현
  - 캔버스 및 drawLandmarks 속성 수정
  - add 버튼 클릭 시 손동작으로 사인을 할 수 있는 캔버스 띄우기
- doing
    - 사인 캡처 & 저장
- todo
- share
    - git 브랜치

양성원

- done
- doing
  - 파일 입력 컴포넌트 생성중, 아이콘만 넣어주면됨

- todo
  - pdf파일 보여주기

- share
  - 파일 입력 이모티콘? 아이콘? 어떻게 할지


신현규

- done
- doing
  - 앱 디자인
- todo
- share

## 0804

김민수

- done
  - 리액트 BrowserRouter, Routes, Route, Link 개념 → "react-router-dom" 라이브러리
  - App.tsx / Home.tsx / Work.tsx 코드 분석

- doing
    - 피그마 1. 웹 페이지 디자인 Work.tsx에 기본 틀 구현
- todo
    - 영역 구분 정리
    - 이미지 사이즈 다루는 법 정리
- share
    - div className 의미

박지선

- done
  - 손 떨림 보완
  - 검지 랜드마크 항상 표시하도록 수정
- doing
    - 손 떨림 추가 보완
- todo
- share
    - 서명란 인식

양성원

- done
  - 파일 upload 기능 생성 완료, 디자인 적용X
    - develop branch merge까지 완료

- doing
  - PDF Viewer 기능 생성 작업 중

- todo
  - PDF Viewer 기능 생성 작업 중

- share

신현규

- done
- doing
  - 앱 디자인
- todo
- share

## 0805

김민수

- done
  - https://tailwindcss.com/ → 적용시키기div 영역 구분 → (Work.tsx / PDFView.tsx)

- doing
  - 사인 추가 화면 → 페이지가 아닌 창으로 띄우기

- todo
  - 다운로드 완료 화면 레이아웃 → End.tsx

- share

박지선

- done
  - 서명을 한 캔버스를 이미지로 변환 후 렌더링
- doing
    - 손 동작으로 서명 이미지 크기 조절
- to do
    - 리팩토링
- share

양성원

- done
- doing
  - PDF Viewer 기능 생성 작업 중
  - 뷰어 기능 뿐만 아니라 편집도 해야하기 때문에 편집까지 고려한 뷰어 기능 설계
- todo
  - PDF Viewer 기능 생성 작업 중
- share
  - 싸인할 때, 정확도? 이슈


신현규

- done
- doing
  - 앱 디자인
- todo
- share

## 0807

김민수

- done
  - CSS module 개념
  - import React from 'react'; 를 꼭 해야하는 이유…
  - [버튼 누르면 -> 모달 창 생성 -> 컴포넌트] 넣기 순서 중 [**버튼 누르면 -> 모달 창 생성] 완료**

- doing
- todo
  - 모달 외부 클릭 → 제거 처리
  - PDFView.tsx의 사인하기 버튼 → Modal.tsx의 모달 띄우기 버튼 → ModalBasic.tsx의 모달창 생성……………….에서 Modal.tsx의 모달 띄우기 버튼 생략하기
  - (후순위)다운로드 완료 화면 레이아웃 → End.tsx
- share

박지선

- done
  - 리액트 설계 공부컴포넌트 의존성 정리

- doing
  - 리팩토링

- todo
- share

양성원

- done
  - react-pdf는 사용 불가 -> viewer 기능 밖에 안됨
  - pdfjs-dist로 이것저것 해봤는데 아직도 안됨.....ㅠㅠ
- doing
  - pdfjs-dist 사용법 공부
  - pdf viewer 개발 중
- todo
  - pdfViewer 개발 마무리
- share

신현규

- done
  - 1차 앱 디자인
- doing
  - 앱 프로토타입 제작
- todo
- share

## 0808

김민수

- done
  - PDFView.tsx의 사인하기 버튼 → Modal.tsx의 모달 띄우기 버튼 → ModalBasic.tsx의 모달창 생성
  - Modal.tsx 삭제
  - useRef 개념
  - 모달 외부 클릭 → 제거 처리
- doing
- todo
  - 디자인 확인 후 기능 다시 정리
  - 다운로드 완료 화면 레이아웃 → End.tsx
- share

박지선

- done
- doing
- todo
- share

양성원

- done
  - pdfViewer 보여주기 완료
- doing
    - pdf 보여주기 직전 로딩 페이지
- todo
    - pdf 보여주기 직전 로딩 페이지
    - pdf 싸인 이미지 붙이기
- share
    - 레이아웃 이슈 커밋 언제쯤????

신현규

- done
  - 앱 프로토타입 디자인 제작
- doing
- todo
  - 코드 분석
- share

## 0810

김민수

- done
    - 이슈 - 브랜치 커밋 (룰 보기)
    - 레이아웃 + 사인란(모달창) 이슈-브랜치 올림
- doing
    - The requested URL returned error: 403  오류 → [https://velog.io/@arthur/GitHub-에러-해결-The-requested-URL-returned-error-403](https://velog.io/@arthur/GitHub-%EC%97%90%EB%9F%AC-%ED%95%B4%EA%B2%B0-The-requested-URL-returned-error-403) 해결방법 → remote: Repository not found. 오류 → … 반복
- todo
    - 피그마 확인 후 기능 정리
- share
    - 스크럼 회의 오타

박지선

- done
    - 손 동작 코드 리팩터링
    - 서명 이미지 크기 조절
    - TypeError: Cannot read properties of null (reading 'video') 에러 처리
- doing
    - 서명 이미지 크기 조절
- todo
- share
    - 서명 이미지 리렌더링

양성원

- done
- doing
- todo
- share

신현규

- done
- doing
    - 앱 디자인 수정
- todo
    - 코드분석
- share

## 0811

중간 점검 및 테스트 작업

## 0812

김민수

- done
  - 피그마 확인 후 깃허브 기능 정리
  - End.tsx 레이아웃
- doing
- todo
    - Work.tsx / Home.tsx / Modal.tsx / ModalBasic.tsx / PDFView.tsx / End.tsx / ModalMasic.module.css → 기능 문서 작성
- share

박지선

- done
  - 이미지 크기 조절 시 리렌더링이 오래 걸리는 문제 해결
- doing
    - 서명 이미지 크기 조절에 적용
- todo
    - 서명 추가, 서명 크기 조절 로직 정리
- share

양성원

- done
- doing
    - 전체 코드 병합 및 트러블 슈팅
- todo
    - 로딩 화면 컴포넌트 디자인
- share

신현규

- done
- doing
- todo
- share

## 0814
김민수

- done
    - 컴포넌트 확인
- doing
    - PDF 서명 작업 페이지 레이아웃 작업 중.. (Edit.tsx)
- todo
    - 피그마 확인 후 기능 정리
- share
    - modal style의 SignatureModal.module.css 파일 삭제?
    - modal의 SignatureModal 사용x?
    - PreviewDisplay 삭제?
    - PDF 파일 잘림?
    - 주석 삭제해도?

박지선

- done
    - 서명 크기 조절 보완
    - 서명 여러 개 추가 가능하도록 수정 (정적)
- doing
    - 서명 이동 구현
- todo
- share

양성원

- done
- doing
- todo
- share

신현규

- done
    - 애플리케이션 디자인
- doing
    - 개발 문서 작성
    - pdf 두 번 렌더링 되는 문제 해결
- todo
- share

## 0815

김민수

- done
  - Home.tsx 컴포넌트 완료
- doing
    - PDF 서명 작업 페이지 레이아웃 + 기능 작업 (Edit.tsx)
- todo
- share
    - 사인 저장 후 저장한 사인 사진 안 보이는 이슈
    - 캠 사용 1, 2분 후 런타임 에러

박지선

- done
  - 서명 캔버스 크기 줄이기
  - 서명 이미지 배경 제거
- doing
    - 서명 이미지 이동 구현
- to do
    - 서명 이미지 클릭 이벤트
- share

양성원

- done
  - 트러블 슈팅 및 머지 작업 완료
  - 로딩화면 페이지 작업 완료
- doing
  - pdf 뷰어 디자인 작업
- todo
  - pdf 뷰어 디자인 작업
- share
  - 디렉터리 구조는 괜찮은지?
  - 코드 파일 맨위 주석된 내용 잘 참고했는지


신현규

- done
  - pdf 두번 렌더링 문제 해결
- doing
  - develop 브랜치 개발 문서 작성
- todo
- share

## 0816

김민수

- done
  - Home.tsx 컴포넌트 완료
- doing
    - SignatureDisplay 작업
- todo
- share

박지선

- done
  - 모달창 닫히게 하기(closeModal 속성 추가)
  - 서명 이미지 이동 기능(복제, 이동, 고정, 삭제)
  - 서명 이미지 이동&크기 조절 기능 통합
- doing
    - 주석 작성
- to do
    - push&merge
    - 디자인 적용
- share

양성원

- done
  - pdfdisplay 문제점 이슈 발견
  - pdfjs-dist -> 읽기 기능만 됨........

- doing
  - pdfdisplay 재개발 해야함....
  - pdf-lib or react-pdf

- todo
  - pdfdisplay 재개발 해야함....

- share

신현규

- done
- doing
- todo
- share

## 0817

김민수

- done
- doing
    - SignatureDisplay 작업 복구 중..
    - 로컬호스트 오류 해결 중..
    - SignatureDisplay 작업
    - SignatureDisplay 레이아웃 복구..
- todo
- share

박지선

- done
    - SignHand 컴포넌트 초기화 기능 추가
    - 컴포넌트 설명 주석 작성
- doing
    - 모달 save, clear 기능
- to do
    - tailwind 적용
- share

양성원

- done
  - pdfDisplay 한페이지씩 로딩
    - 버그 있음, 처음 로딩하고 나서 페이지 안뜸
    - 다음 페이지 누르면 처음에 1 페이지가  한번 더 뜨고 다음 페이지로 넘어감
- doing
  - pdfDisplay 버그 수정
- todo
  - pdfDisplay 버그 수정
- share

신현규

- done
  -  코드 분석 
- doing 
  - 외주 (금요일까지) 
- todo
  - pdf preview share

## 0818

김민수

- done
    - Home 컴포넌트 커밋
    - 로컬호스트 오류 해결
    - SignatureDisplay 작업 복구 90%
- doing
    - SignatureDisplay 작업
    - SignatureDisplay 레이아웃 복구
- todo
- share

박지선

- done
- doing
    - 사인 모달 버튼 기능&디자인 적용
- to do
- share

양성원

- done
  - cavnas 태그 공부
- doing
  - 외주 (금요일까지)
  - pdfPreview 기능 구현
- todo
  - pdfDisplay 버그 수정
- share

## 0819

## 0820

## 0821

## 0822

## 0823

## 0824

## Scrum template

김민수

- done
  - 
- doing
  - 
- todo
  - 
- share
  - 

박지선

- done
  - 
- doing
  - 
- todo
  - 
- share
  - 

양성원

- done
  - 
- doing
  - 
- todo
  - 
- share
  - 

신현규

- done
  - 
- doing
  - 
- todo
  - 
- share
  - 