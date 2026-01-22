# 📘 어셈블 네트웍스

- [레포지토리 네이밍 컨벤션](#레포지토리-네이밍-컨벤션)
  - [1. Kebab Case 사용](#1-kebab-case-사용)
  - [2. 소문자만 사용](#2-소문자만-사용)
  - [3. 프로젝트 유형별 Suffix 규칙](#3-프로젝트-유형별-suffix-규칙)
  - [4. 네이밍 구조](#4-네이밍-구조)
  - [5. 버전 관리](#5-버전-관리-선택)

## 🎯 레포지토리 네이밍 컨벤션

### 1. Kebab Case 사용

- 모든 레포지토리 이름은 **케밥 케이스(kebab-case)** 로 작성한다.
- 단어 간 구분은 하이픈(`-`)을 사용한다.

**예시**

    user-auth-service
    dessert-delivery-app
    admin-dashboard

---

### 2. 소문자만 사용

- 영문 **소문자**, 숫자, 하이픈(`-`)만 허용한다.
- 대문자 및 기타 특수문자는 사용하지 않는다.

**허용**

    payment-service
    order-api-v2

**금지**

    PaymentService
    order_API

---

### 3. 프로젝트 유형별 Suffix 규칙

프로젝트 성격에 따라 지정된 접미사를 반드시 사용한다.

| 유형                            | Suffix      | 설명                 | 예시                      |
| ------------------------------- | ----------- | -------------------- | ------------------------- |
| 그누보드 기반 프로젝트          | `-gnuboard` | Gnuboard 기반 사이트 | `law-consulting-gnuboard` |
| 프론트엔드 (Front Office)       | `-fo`       | 사용자 웹            | `dessert-shop-fo`         |
| 관리자 / 백오피스 (Back Office) | `-bo`       | 관리자 웹            | `dessert-shop-bo`         |
| 서버 / 백엔드                   | `-server`   | API 및 비즈니스 서버 | `dessert-shop-server`     |

### 4. 네이밍 구조

    {service-name}-{project-type}

**예시**

    dessert-delivery-fo
    dessert-delivery-bo
    dessert-delivery-server
    community-portal-gnuboard

---

### 5. 버전 관리 (선택)

버전이 필요한 경우 suffix 뒤에 버전을 붙인다.

    dessert-delivery-server-v2
    order-api-server-v1
