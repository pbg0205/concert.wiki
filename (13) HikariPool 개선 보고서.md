# HikariPool 개선 보고서

## [1] 사용자 포인트 충전 API 응답 지연 개선

### (1) 테스트 조건

#### 1. 로컬 환경 H/W spec

|    타입     |              값              |
|:---------:|:---------------------------:|
|    모델명    |        MacBookPro16         |
| processor | 8코어 Intel Core i9 (2.3 GHz) |
|  memory   |            16GB             |

<br>

#### 2. 테스트 환경

- 1분 동안 VU 100 을 유지하면서 사용자 포인트 충전 요청

```javascript
export let options = {
  scenarios: {
    constant_load: {
      executor: 'constant-vus', // 일정한 VU 수 유지
      vus: 100,               // 100명의 동시 사용자
      duration: '1m',           // 1분 동안 실행
    },
  },
};
```

<br>

#### 3. 테스트 데이터 양

1. 유저
    - 유저 데이터 - 10만건
2. 콘서트
    - 콘서트 데이터 - 10만 1천 20 건
    - 콘서트 스케줄 데이터 - 10만 3천 60 건
    - 콘서트 좌석 데이터 - 1420만 건
        - 콘서트 스케줄 회당 좌석 100건
        - 콘서트 스케줄 회당 좌석 1000건
        - 콘서트 스케줄 회당 좌석 20,000건

#### 4. VM Option

```
-Xmx2048m
-Dfile.encoding=UTF-8
```

<br>

### (2) 사용자 포인트 충전 API 응답 지연 지점 파악

**1. 목표 응답 시간 미달성 (1s << 1.64s)**

- 목표 응답 시간 1s 이하 대비, 현재 응답 시간 `p(90)=1.2s` , `p(95)=1.64s` 으로 응답 시간 개선 필요

| 항목                                                                                                                                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `test results`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/142eae06-1c3c-4d9b-92c1-a5794dcdf3bb" />      |
| `http_req_duration`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/cff89fa1-ba15-4e57-9ced-97b9c0be5660" /> |
| `http_req_blocked`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/0802d2f9-1052-4b92-874b-a65d27981b5c" />  |

<br>

**2. 사용자 조회 쿼리에서 응답 지연 확인**

- intellij profiler 기반하여, 사용자 조회 응답에 지연이 있음을 확인
- 사용자 조회 응답 sql execution 39ms 임을 보아 조회 쿼리 개선이 개선 포인트로는 부적합 판단

| 항목                                                                                                                                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `intellij profiler`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/5f28e07b-e724-4dea-a28e-9f5eb916bdd7" /> |
| `sql execution time (39ms) `<br><br><img src="https://github.com/user-attachments/assets/fa0dc368-34c5-4fee-a68d-4c479415f689" width="700">      |

<br>

**3. 제한된 hikariCP 최대 풀 사이즈로 인한 커넥션 조회 지연으로 예상**

- 사용자 요청의 증가함에 따라 mysql used_connection 이 유지함
- 제한된 최대 hikariCP 값으로 인해 db connection 획득 지연으로 예상
    - `mysql max_connection=151`
    - `spring.datasource.hikari.maximum-pool-size=10`

| 항목                                                                                                                                                                        |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `mysql used_connections `<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/70895e3e-f3aa-43c2-b8c0-2b0cb80af559" />                    |
| `mysql max_connections`<br><br><img width="500" alt="Image" src="https://github.com/user-attachments/assets/fa5a1717-b334-4318-b282-11c3548c983b" />                      
| `spring.datasource.hikari.maximum-pool-size`<br><br><img width="679" alt="Image" src="https://github.com/user-attachments/assets/da8e8e23-5220-41f6-a19a-f7b4128ea022" /> 

<br>

### (3) spring.datasource.hikari.maximum-pool-size 재조정

1. HikariCP reference 기반 hikariCP 값 재조정
   - reference - [[HikariCP] About-Pool-Sizing](https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing#connections--core_count--2--effective_spindle_count)
    - spring.datasource.maximum-pool-size=17

```
connections = (core_count * 2) + effective_spindle_count

17 = 8(core 수) * 2 + 1 (I/O 채널 수)
```

- core_count : cpu core 갯수
- effective_spindle_count : 효과적인 스핀들(디스크 또는 I/O 채널) 개수

<br>

### (4) hikari pool 수정 후, 포인트 충전 API 테스트

**1. 목표 응답 시간 달성**

- 목표 응답 시간 1s 이하 대비, 현재 응답 시간 `p(90)=481.53ms` , `p(95)=520.39ms` 으로 응답 시간 개선 필요
- hikariCP 적용 이전 TPS(=126) 대비, 적용 후 89% 개선 (TPS=239)


| 항목                                                                                                                                               |
|--------------------------------------------------------------------------------------------------------------------------------------------------|
| `test results`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/47484480-92aa-4da1-ba52-601df5e641c8" />      |
| `http_req_duration`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/46951579-c2e8-46e0-bbf5-71da25adc3dc" /> |
| `http_req_blocked`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/1cd3c7e8-99f7-4515-ae16-8102365c52a5" />  |

<br>

**2. mysql connection 변화 확인**

- `spring.datasource.hikari.maximum-pool-size=17` 기준 mysql connection 증가 확인

| 항목                                                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------|
| `mysql connection`<br><br><img width="700" alt="Image" src="https://github.com/user-attachments/assets/575acd56-e2df-42b6-95f7-aeec516e1b25" /> |
