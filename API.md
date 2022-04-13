## 환자정보 CRUD

- [x] 환자등록 (/patient/)
  - [x] chartId 중복 체크(unique로 설정) 
  - [x] lastVisit은 등록 날짜로 기본 설정, firstVisit은 값이 있으면 그 값으로, 없으면 등록 날짜로 받기 
  - [x] income에서 환자 재방문 시 lastVisit 변경
- 환자정보 조회
  - [x] 환자정보 1명 조회 (/patient/{patientId})
  - [x] 환자정보 이름으로 조회 (/patient?name=임꺽정) - 복수 환자 확인 가능
  - [x] 환자정보 전체 조회
- [x] 환자정보 수정 (/patient/환자id)
- [x] 환자정보 삭제 (/patient/환자id)
---

## 매출 CRUD

- [x] 매출 등록 (/income/{patientId})
- 매출 조회
  - [x] 건별 (/income/{incomeId})
  - [x] 일별 (/income/day/해당날짜)
  - [x] 월별 (/income/month/해당월)
  - [x] 년별 (/income/year/해당년)
  - [x] 기간별 (/income?date1=2022-01-01&date2=2022-03-01)
  - [x] 환자별 (/income/patient/{id})

- 매출 수정 
  - [x] 매출 내용 수정(/income/{incomeId}/info)
  - [x] 매출 환자 수정(/income/{incomeId}/patient)
- [x] 매출 삭제 (/income/{incomeId})

---

## 거래처 CRUD

- [ ] 거래처 등록 (/vendor/)
- 거래처 조회 
  - [ ] 한개  (/vendor/거래처아이디)
  - [ ] 전부  (/vendor/)
- [ ] 거래처 수정 (/vendor/거래처아이디)
- [ ] 거래처 삭제 (/vendor/거래처아이디)

---

## 매입 CURD

- [ ] 매입 추가 (/outcome/)
- 매입 조회
  - [ ] 일별 (/outcome/day/해당날짜)
  - [ ] 월별 (/outcome/month/해당월)
  - [ ] 년별 (/outcome/year/해당년도)
  - [ ] 기간별 (/outcome/???)
  - [ ] 거래처별 (/outcome/vendor/{id})
- [ ] 매입 수정 (/outcome/day/해당날짜)
- [ ] 매입 삭제 (/outcome/day/해당날짜)

---

## 재고 CRUD

- [ ] 재고 추가(/stock/)
- 재고 조회
  - [ ] 한 품목 (/stock/재고id)
  - [ ] 전체 재고 (/stock/)
- [ ] 재고 수정 (/stock/재고id)
- [ ] 재고 삭제 (/stock/재고id)