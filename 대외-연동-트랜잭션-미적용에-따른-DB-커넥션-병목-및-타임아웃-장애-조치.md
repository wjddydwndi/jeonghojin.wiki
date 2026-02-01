# 대외 연동 트랜잭션 미적용에 따른 DB 커넥션 병목 및 타임아웃 장애 조치

> **요약(1줄)**: B 모듈 환불 로직의 `@Transactional` 누락으로 DB 커넥션을 단계별로 반납/재획득하며 커넥션 풀 경합이 발생했고, 그 결과 A 모듈의 Read Timeout 초과로 “은행 처리 완료 vs 내부 미반영” 데이터 불일치가 발생하여, 트랜잭션 적용 및 유사 로직 전수 조치로 안정화했다.  
> **핵심 포인트**: (1) 외부 API 호출 + DB I/O 혼재 로직의 트랜잭션 경계 설정 (2) 커넥션 풀 경합/대기 제거 (3) 유사 로직(송금/입금예정 등록 등) 확산 방지

---

## 목차
- [1. 문제 발생 개요](#1-문제-발생-개요)
- [2. 원인 분석](#2-원인-분석)
- [3. 장애 영향](#3-장애-영향)
- [4. 조치 내용](#4-조치-내용)
- [5. 재발 방지 대책](#5-재발-방지-대책)
- [정리](#정리)

---

## 1. 문제 발생 개요

- **현상:** A 모듈(API 서버)이 B 모듈(은행 연동 서버)로 환불 요청을 보낼 시, 간헐적으로 **Read Timeout** 발생.
- **특이사항:** B 모듈(은행 측)에서는 처리가 완료되었으나, A 모듈이 응답을 받지 못해 **고객 환불 데이터가 불일치**하는 현상 발생.

---

## 2. 원인 분석

- **비효율적인 커넥션 관리:** B 모듈 내 로직에 `@Transactional` 선언이 누락되어, DB 접근이 필요한 개별 스텝마다 커넥션을 **매번 새로 획득/반납**하는 작업이 반복됨.
- **커넥션 획득 대기 발생:** 커넥션을 유지하지 못하고 반납/재획득을 반복하던 중, 타 요청에 의해 커넥션 풀이 점유되면서 실행 중 로직이 **커넥션 획득 대기**에 빠짐.
- **타임아웃 유발:** 커넥션 재획득 대기 시간이 길어지면서 A 모듈의 **Read Timeout 설정 시간**을 초과함.

---

## 3. 장애 영향

- **데이터 불일치:** 외부 기관(은행) 이체는 성공했으나 내부 DB에는 결과가 미반영되어 **환불 누락** 발생.
- **운영 리소스 증가:** 누락된 환불 건에 대한 **전수 조사** 및 **수동 데이터 보정** 작업 필요.

---

## 4. 조치 내용

- **명시적 트랜잭션 적용:** B 모듈의 환불 로직에 `@Transactional`을 적용하여 한 트랜잭션 내에서 **단일 커넥션 공유**가 가능하도록 수정.
- **병목 구간 해소:** 커넥션 점유 대기 현상을 제거하여 로직 수행 속도 정상화.
- **전수 조사 및 조치:** 동일한 현상이 발생할 수 있는 유사 로직(송금, 입금 예정 등록 등)을 추적하여 동일 조치 적용.

<details>
  <summary><strong>변경 전/후 비교(의사코드) 보기</strong></summary>

```text
// 수정 전: 각 단계마다 커넥션 획득 시도 (병목 발생)
public void refund(id):
    STEP 1: DB에서 환불 정보 조회 (Connection A 사용/반납)
    STEP 2: 은행 API 호출 (대기 시간 발생)
    STEP 3: DB에 결과 저장 (Connection B 획득 시도 - 여기서 대기 발생!)

// 수정 후: 전체 과정을 하나의 트랜잭션으로 묶음 (안정적)
@Transactional
public void refund(id):
    STEP 1: DB에서 정보 조회 (Connection A 점유 시작)
    STEP 2: 은행 API 호출 (Connection A 유지)
    STEP 3: DB에 결과 저장 (점유 중인 Connection A 즉시 사용)
    (트랜잭션 종료 시 커넥션 반납)
</details>


<html>
<body>
<!--StartFragment--><h2 data-start="1877" data-end="1891">5. 재발 방지 대책</h2>
&lt;details&gt;
  &lt;summary&gt;&lt;strong&gt;✅ 대외 기관 연동 로직 가이드 (펼치기)&lt;/strong&gt;&lt;/summary&gt;
<h3 data-start="1966" data-end="1993">대외 기관 연동 트랜잭션/커넥션 관리 원칙</h3>
<ul data-start="1994" data-end="2203">
<li data-start="1994" data-end="2103">
<p data-start="1996" data-end="2103">은행/결제사 등 <strong data-start="2005" data-end="2039">외부 API 호출과 DB I/O가 병행되는 서비스 로직</strong>은 반드시 단일 트랜잭션(<code data-start="2053" data-end="2069">@Transactional</code>) 내에서 처리하여 커넥션 점유의 <strong data-start="2088" data-end="2095">원자성</strong>을 확보합니다.</p>
</li>
<li data-start="2104" data-end="2203">
<p data-start="2106" data-end="2203">하나의 요청에서 여러 번의 DB 접근(Select/Update)이 일어날 때, 중간에 커넥션을 반납하고 재획득하는 과정에서 발생하는 <strong data-start="2180" data-end="2191">풀 경합/대기</strong>를 사전에 차단합니다.</p>
</li>
</ul>
<h3 data-start="2205" data-end="2220">운영/리뷰 체크리스트</h3>
<ul data-start="2221" data-end="2379" class="contains-task-list">
<li data-start="2221" data-end="2256" class="task-list-item">
<p data-start="2227" data-end="2256"><input disabled="" type="checkbox"> 외부 API 호출 전/후 DB Update가 있는가?</p>
</li>
<li data-start="2257" data-end="2288" class="task-list-item">
<p data-start="2263" data-end="2288"><input disabled="" type="checkbox"> 트랜잭션 경계가 서비스 로직 전체를 감싸는가?</p>
</li>
<li data-start="2289" data-end="2334" class="task-list-item">
<p data-start="2295" data-end="2334"><input disabled="" type="checkbox"> 외부 호출 대기 시간이 길어질 경우에도 커넥션 풀 고갈 위험이 없는가?</p>
</li>
<li data-start="2335" data-end="2379" class="task-list-item">
<p data-start="2341" data-end="2379"><input disabled="" type="checkbox"> 유사 로직(송금/입금예정 등록/환불 등)에서 동일 패턴이 존재하는가?</p>
</li>
</ul>
&lt;/details&gt;
<hr data-start="2393" data-end="2396">
<h2 data-start="2398" data-end="2403">정리</h2>
&lt;details&gt;
  &lt;summary&gt;&lt;strong&gt;📌 Bad vs Good 비교표 (펼치기)&lt;/strong&gt;&lt;/summary&gt;
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
구분 | 미적용 (Bad) | 적용 (Good)
-- | -- | --
동작 방식 | DB 접근마다 커넥션 개별 획득/반납 | 로직 시작 시 커넥션 점유 후 종료 시 반납
자원 효율 | 커넥션 풀 경합 발생 가능성 높음 | 단일 커넥션으로 안정적인 흐름 보장
장애 위험 | 재획득 대기 중 타임아웃 발생 | 로직 연속 수행으로 타임아웃 최소화

</div></div>
&lt;/details&gt;<!--EndFragment-->
</body>
</html>