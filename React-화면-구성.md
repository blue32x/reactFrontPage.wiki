# React 화면 구성
---
## 화면 구조
```
SAP(Single Application Page)

  Index.js
     |
       -- Menu.js
     |
       -- App.js
     |

```
## 컴포넌트

|컴포넌트명|컴포넌트기능|
|---:|:---:|
|App.js  | 화면이 Main Frame
|CompanyInfosModal.js | 업체 조회 버튼 클릭 시 화면에 발생하는 modal
|CompanyInqueryScreen.js | Main Frame에서 업체명,업체전화번호를 입력으로 등록된 업체 조회
|CompanyRegister.js | 신규 업체가 발생했을 때 사용하는 업체등록 화면
|Menu.js | App.js에 어떠한 화면을 렌더링 할지 선택하는 버튼이 렌더링된 화면
|OrderContentsScreen.js | 주문내역 조회 화면
|OrderManage.js | 주문관리 화면 reactStrap에서 제공하는 탭 기능을 사용하여 주문등록, 주문내역조회 화면 제공
|OrderRegistrationScreen.js | 주문등록 화면

