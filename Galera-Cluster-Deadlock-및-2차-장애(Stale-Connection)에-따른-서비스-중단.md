# Galera Cluster Deadlock 및 2차 장애(Stale Connection)에 따른 서비스 중단

> **요약(1줄)**: Galera 환경에서 고경합 UPSERT 구간의 락 경합(Deadlock/Lock Wait)로 처리량이 급감했고, DB 강제 재기동 이후 Stale Connection이 잔존하며 2차 장애가 발생해 WAS/외부 모듈 재기동까지 포함한 복구 절차를 정립했다.  
> **핵심 포인트**: (1) UPSERT 경합 구간 식별 및 로직 분해 (2) DB 재기동 후 WAS Connection Pool 초기화 (3) 외부 모듈 포함한 순차 복구 Runbook  
> **복구 절차 요약**: **DB Force Restart → WAS Restart(Connection Pool 초기화) → External Module Restart**  
> **범위/영향**: 전사 API 지연/불가 + 대외 연동(입금 알림 등) 중단 + 복구 지연(2차 장애)

---

## 목차
- [문제 발생 개요](#문제-발생-개요)
- [원인 분석](#원인-분석)
- [장애 영향](#장애-영향)
- [조치 내용](#조치-내용)
- [재발 방지 대책](#재발-방지-대책)
- [Runbook 체크리스트](#runbook-체크리스트)

---

### 문제 발생 개요

Galera Cluster 기반의 분산 데이터베이스 환경에서 트랜잭션 처리 지연과 세션 대기(Wait) 현상이 급증하며 서비스 장애가 시작되었습니다. 이로 인해 메인 API 서버를 포함한 전사 서비스의 요청 처리가 지연/불가 상태로 전환되었고, 대외 연동(예: 광주은행 입금 알림) 프로세스 또한 중단되었습니다.

초기 대응으로 DB 프로세스를 강제로 재기동하여 **DB 접속 가용성**은 확보하였으나, 이후 애플리케이션(WAS) 레벨에서 **이미 끊어진 DB 연결을 재사용하려는 Stale Connection(유효하지 않은 커넥션)** 문제가 발생하여 서비스가 즉시 복구되지 않았습니다. 결국 API 서버 및 연관 외부 연동 모듈을 순차적으로 재시작하여 Connection Pool을 초기화한 뒤에야 전체 서비스가 정상화되었습니다.

---

### 원인 분석

1. **트랜잭션 락 경합 증가 및 Deadlock/Lock Wait 발생**
    
    **관측된 현상**
<details>
  <summary><strong>로그 보기(펼치기)</strong></summary>

<pre>
    [20xx-01-14 11:17:05 KST] [DEBUG] : albatross-dbpool - Closing connection net.sf.log4jdbc.ConnectionSpy@34d06a6c: (connection has passed maxLifetime)  -
    [20xx-01-14 11:17:06 KST] [DEBUG] : mercury-dbpool - Closing connection net.sf.log4jdbc.ConnectionSpy@7369d717: (connection is evicted or dead)  -
    [20xx-01-14 11:17:06 KST] [ERROR] [POST]/crs/member/auth/verification/status: [355] Exception 예외 발생: 기타 예외가 발생하여 요청처리가 중단되었다.
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserLoginTryMapper.insert-Inline
    ### The error occurred while setting parameters
    ### SQL: /* insert */      INSERT mercury.t_user_login_try (       id     ) VALUES (       ?     )     ON DUPLICATE KEY UPDATE     retry_cnt = (retry_cnt + 1);
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction  -- xxx.xxx.xxx.xxx - COSMONEY_IOS
    [20xx-01-14 11:17:06 KST] [ERROR] [POST]/crs/member/auth/verification/status: org.springframework.dao.DeadlockLoserDataAccessException is occurred!  -- xxx.xxx.xxx.xxx - COSMONEY_IOS
    org.springframework.dao.DeadlockLoserDataAccessException:
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserLoginTryMapper.insert-Inline
    ### The error occurred while setting parameters
    ### SQL: /* insert */      INSERT mercury.t_user_login_try (       id     ) VALUES (       ?     )     ON DUPLICATE KEY UPDATE     retry_cnt = (retry_cnt + 1);
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction
            at org.springframework.jdbc.support.SQLErrorCodeSQLExceptionTranslator.doTranslate(SQLErrorCodeSQLExceptionTranslator.java:263)
            at org.springframework.jdbc.support.AbstractFallbackSQLExceptionTranslator.translate(AbstractFallbackSQLExceptionTranslator.java:73)
            at org.mybatis.spring.MyBatisExceptionTranslator.translateExceptionIfPossible(MyBatisExceptionTranslator.java:75)
            at org.mybatis.spring.SqlSessionTemplate$SqlSessionInterceptor.invoke(SqlSessionTemplate.java:447)
            at com.sun.proxy.$Proxy97.insert(Unknown Source)

    [20xx-01-14 11:34:03 KST] [ERROR] [POST]/crs/remit/send: [351] Exception 예외 발생: 기타 예외가 발생하여 요청처리가 중단되었다.
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserPinNumberMapper.updateUserPinNumber-Inline
    ### The error occurred while setting parameters
    ### SQL: /*updateUserPinNumber*/         UPDATE t_user_pin_number          SET pin = ?,                                           prev_status = status,                 status = ?,
                                    try_count = ?,                                                                     auth_status = ?,
          update_time = now()          WHERE user_id = ?
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction  -- xxx.xxx.xxx.xxx - COSMONEY_IOS
    [20xx-01-14 11:34:03 KST] [ERROR] [POST]/crs/remit/send: org.springframework.dao.DeadlockLoserDataAccessException is occurred!  -- xxx.xxx.xxx.xxx - COSMONEY_IOS
    org.springframework.dao.DeadlockLoserDataAccessException:
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserPinNumberMapper.updateUserPinNumber-Inline
    ### The error occurred while setting parameters
    ### SQL: /*updateUserPinNumber*/         UPDATE t_user_pin_number          SET pin = ?,                                           prev_status = status,                 status = ?,
                                    try_count = ?,                                                                     auth_status = ?,
          update_time = now()          WHERE user_id = ?
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction
            at org.springframework.jdbc.support.SQLErrorCodeSQLExceptionTranslator.doTranslate(SQLErrorCodeSQLExceptionTranslator.java:263)
            at org.spring
    		
    		
    		

    [20xx-01-14 18:08:29 KST] [ERROR] [POST]/crs/pin/validation: [19167] Exception 예외 발생: 기타 예외가 발생하여 요청처리가 중단되었다.
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserPinNumberMapper.updateUserPinNumber-Inline
    ### The error occurred while setting parameters
    ### SQL: /*updateUserPinNumber*/         UPDATE t_user_pin_number          SET prev_status = status,                 status = ?,                                           try_count = ?,
                                                                                                       update_time = now()          WHERE user_id = ?
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction  -- xxx.xxx.xxx.xxx - COSMONEY_ANDROID
    [20xx-01-14 18:08:29 KST] [ERROR] [POST]/crs/member/auth/verification/status: [18630] Exception 예외 발생: 기타 예외가 발생하여 요청처리가 중단되었다.
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserLoginTryMapper.insert-Inline
    ### The error occurred while setting parameters
    ### SQL: /* insert */      INSERT mercury.t_user_login_try (       id     ) VALUES (       ?     )     ON DUPLICATE KEY UPDATE     retry_cnt = (retry_cnt + 1);
    ### Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ; SQL []; Deadlock found when trying to get lock; try restarting transaction; nested exception is com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when tryin
    g to get lock; try restarting transaction  -- xxx.xxx.xxx.xxx - COSMONEY_IOS
    [20xx-01-14 18:08:29 KST] [ERROR] [POST]/crs/user/login: [18977] Exception 예외 발생: 기타 예외가 발생하여 요청처리가 중단되었다.
    ### Error updating database.  Cause: com.mysql.jdbc.exceptions.jdbc4.MySQLTransactionRollbackException: Deadlock found when trying to get lock; try restarting transaction
    ### The error may involve com.coinplug.albatross.server.mapper.cps.UserLoginTryMapper.delete-Inline
    ### The error occurred while setting parameters
    ### SQL: /* delete */      DELETE FROM t_user_login_try     WHERE id = ?
    ```
        </pre>
</details>
    - 장애 시점 DB/애플리케이션 로그에서 특정 테이블 대상 `INSERT ... ON DUPLICATE KEY UPDATE`(UPSERT) 실행 구간에 **Deadlock/Lock 관련 예외 및 타임아웃**이 다수 확인되었습니다.
    - 동시에 세션 대기(Wait)와 처리 지연이 누적되며 전체 처리량이 급격히 감소했고, 외부에서는 “세션 멈춤(Hang)”처럼 관측되었습니다.
    
    **추정 원인**
    
    UPSERT는 유니크 인덱스 기반으로 “존재 판별 + 갱신”이 결합된 형태라, 고부하·동시성 상황에서 핫키(Hot Key) 경합, 인덱스/레코드 락(Next-key 포함) 경합, Lock Wait 누적이 발생하기 쉽습니다.
    
    이 과정에서 일부 트랜잭션은 Deadlock으로 롤백되더라도, 병렬로 존재하는 다수 트랜잭션이 Lock Wait에 걸리면 전체 처리량이 급격히 감소하며 “세션 멈춤(Hang)”처럼 관측될 수 있습니다.
    
    > **왜 UPSERT에서 대기가 늘어날까?**
    > - UPSERT는 한 번의 쿼리에서 **있으면 업데이트, 없으면 인서트**를 처리.
    > - 동시에 여러 요청이 같은 키를 건드리면 DB는 데이터가 꼬이지 않도록 **먼저 잡은 작업이 끝날 때까지 다른 작업을 기다리게** 함.
    > - 이 “기다림(락 대기)”이 길어지면 DB가 다운되지 않아도 처리 속도가 크게 떨어져 **응답이 멈춘 것처럼 보이게 됨.**

1. **Galera 환경의 지연 증폭 가능성**
    
    본 장애는 우선적으로 **애플리케이션 로그에서 확인된 InnoDB 락 대기/경합** 이슈로 인해 처리량이 급격히 감소한 것으로 판단됩니다.
    
    다만 Galera Cluster 환경에서는 **여러 노드에서 동시에 쓰기(Write)가 발생하는 경우**, 노드 간 동기화 과정에서 지연이 **추가로 커질 수 있어**, 해당 여부는 **인프라와 클러스터 지표를 기준으로 교차 확인**이 필요합니다.
    
    > **Galera 영향은 어떻게 다루나?**
    > - 우선 원인은 **DB 내부 락 대기(경합)**로 보고, 애플리케이션 로그에서 **쿼리 집중/타임아웃 패턴**을 먼저 확인.
    > - Galera는 상황에 따라 지연을 **증폭**할 수 있어, 클러스터 지표(`wsrep_*`)는 **인프라와 협업해 교차 검증**하는 범위로 관리

2. **DB 재기동 이후 Stale Connection 잔존 (Secondary Failure)**
    
    DB 프로세스 강제 재기동으로 기존 네트워크 소켓이 끊어졌으나, WAS의 Connection Pool(HikariCP)이 이를 즉시 정리하지 못해 **유효하지 않은 커넥션이 일정 시간 잔존하였습니다.**
    
    그 결과 애플리케이션에서 `Read timed out / SocketTimeoutException` 오류가 반복되었고, WAS 재기동을 통해 Pool을 초기화한 뒤 최종 복구되었습니다.

---

### 장애 영향

- **서비스 가용성**: 장애 지속 시간 동안 전체 API 요청 처리 지연/불가, Web/App 타임아웃 발생
- **대외 연동 영향**: 입금 알림 등 실시간 처리가 필요한 대외 연동 프로세스 중단
- **운영 영향**: 1차 DB 복구 이후에도 Stale Connection으로 2차 장애가 발생하여 추가 조치(재시작) 및 원인 파악 리소스 소요

---

### 조치 내용

**[Step 1] DB Force Restart**

- 일반 재시작 명령이 내부 대기 상태로 응답하지 않음을 확인
- OS 레벨에서 DB 프로세스를 강제 종료 후 재기동하여 DB 접속 가용성을 우선 확보

**[Step 2] WAS Restart (Connection Pool 초기화)**

- DB 복구 후에도 `Read timed out` 오류 지속 확인
- 서버 재기동으로 Connection Pool 초기화 및 신규 핸드셰이크 유도

**[Step 3] External Module Restart**

- 별도 프로세스(Java 모듈, BankService) 장애 지속 확인
- PID 식별 후 강제 종료 및 재기동하여 최종 정상화

---

### **재발 방지 대책**

**트랜잭션 경합 완화 및 자동 회복력 강화**

**고경합 UPSERT 로직 분해 및 락 경합 완화**: 장애 시점에 예외가 집중된 `INSERT ... ON DUPLICATE KEY UPDATE` 구문을 해체하여, **사전 존재 여부(COUNT) 확인 후 INSERT/UPDATE로 분기**하는 방식으로 변경했습니다. 이를 통해 “존재 판별 + 갱신”이 한 번에 결합된 구문에서 발생하던 경합을 분리하고, 케이스별로 처리 흐름을 통제할 수 있도록 구조를 단순화했습니다.

**동시성 경합 시나리오에 대한 안전 처리**: 동시성 환경에서는 COUNT 이후 INSERT 시점에 경합이 발생할 수 있으므로, **중복키(duplicate key) 발생 시 UPDATE로 전환하는 예외 처리**를 통해 정상적인 경합 상황에서도 트랜잭션이 실패로 확산되지 않도록 안정성을 확보했습니다.

예시 코드 : 

```sql
// 수정전
INSERT INTO test1 (pk, name)
VALUES
(1, '1'),
(2, 'b')
ON DUPLICATE KEY UPDATE name=VALUES(name))

// 수정 후
public void updateFailCount(String id) {
  if (count(id) > 0) {
    updateCount(id);
  } else {
    insert(id);
  }
}