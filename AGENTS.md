# JavaScript (ECMA) 코딩 및 JSDoc 작성 규칙

## 1. 개요 및 목적 (Context & Purpose)
ECMAScript 최신 표준 명세를 준수하여 코드의 이식성과 런타임 안정성을 확보하고, 클래스·함수·변수 전반에 걸쳐 규격화된 JSDoc 문서를 의무화하여 코드 가독성, 타입 추론 및 정적 분석 효율성을 극대화합니다.

## 2. 핵심 준수 사항 (Core Constraints)

### 2.1 ECMAScript 명세 준수
- 비표준 구문이나 벤더 전용(Vendor-specific) 확장 기능의 사용을 금지하고, 공식 ECMAScript 표준 문법을 엄격히 준수하십시오.
- 모듈 시스템은 표준 ES Modules(`import` / `export`)을 우선 사용하되, CommonJS 환경인 경우 프로젝트 컨벤션에 맞추어 일관성을 유지하십시오.

### 2.2 JSDoc 주석 작성 의무화 대상
- **클래스 (Class)**: 클래스의 역할, 책임 및 생성자 매개변수를 명확히 설명하십시오.
- **변수 (Variable)**: 전역 변수, 모듈 레벨 상수, 주요 상태 관리 변수에는 `@type` 태그를 사용하여 타입과 목적을 기술하십시오.
- **함수 및 메서드 (Function / Method)**: 모든 선언형 함수, 화살표 함수, 클래스 메서드에 함수 단위 JSDoc을 필수로 작성하십시오.

### 2.3 함수 레벨 JSDoc 구성 상세 규칙
1. **명확한 기능 설명**: 함수 상단에 해당 함수가 수행하는 비즈니스 로직과 역할을 모호함 없이 구체적으로 서술하십시오.
2. **`@param` 태그 (필수)**:
   - 모든 매개변수에 대해 `{타입}`과 명확한 설명을 작성하십시오.
   - 구조 분해 할당(Destructuring)이나 선택적 매개변수(`[param]`)인 경우에도 내부 필드 타입을 누락 없이 기술하십시오.
3. **`@returns` 태그 (필수)**:
   - 반환 데이터가 존재하는 경우 반환 `{타입}`과 설명 작성을 필수로 합니다.
   - 반환값이 없는 함수인 경우에도 `@returns {void}`를 명시하여 함수의 반환 계약을 분명히 하십시오.
4. **`@async` 태그 및 위치 규칙 (비동기 함수 필수)**:
   - `async` 키워드가 선언되었거나 `Promise`를 반환하는 비동기 함수인 경우 `@async` 태그를 반드시 작성하십시오.
   - **가독성 향상을 위해 `@async` 태그는 마지막 `@param` 또는 `@returns` 태그 작성 후, 한 줄의 공백을 두고 그 아랫줄에 배치하십시오.**

## 3. 코드 패턴 및 사례 (Good vs Bad Examples)

### 3.1 변수 및 클래스 JSDoc

#### 올바른 패턴 (Good)
```javascript
/**
 * 사용자 세션 토큰 만료 시간 (단위: 밀리초)
 * @type {number}
 */
const SESSION_EXPIRATION_MS = 3600 * 1000;

/**
 * 사용자 인증 및 토큰 발급을 관리하는 서비스 클래스
 */
class AuthService {
  /**
   * AuthService 인스턴스를 생성합니다.
   * @param {Object} options 설정 옵션
   * @param {string} options.apiEndpoint 인증 서버 엔드포인트 URL
   */
  constructor({ apiEndpoint }) {
    this.apiEndpoint = apiEndpoint;
  }
}
```

### 3.2 동기 및 비동기 함수 JSDoc (@async 위치 규칙 준수)

#### 올바른 패턴 (Good - 동기 함수)
```javascript
/**
 * 주어진 금액에 지정된 할인율을 적용하여 최종 결제 금액을 계산합니다.
 *
 * @param {number} amount 원금액 (0 이상의 정수)
 * @param {number} discountRate 할인율 (0.0 ~ 1.0)
 * @returns {number} 할인이 적용된 최종 금액
 */
function calculateDiscount(amount, discountRate) {
  if (amount < 0 || discountRate < 0 || discountRate > 1) {
    throw new Error('유효하지 않은 입력값입니다.');
  }
  return Math.floor(amount * (1 - discountRate));
}
```

#### 올바른 패턴 (Good - 비동기 함수 및 @async 배치)
```javascript
/**
 * 사용자 식별자(ID)를 기반으로 원격 저장소에서 사용자 정보를 조회합니다.
 *
 * @param {string} userId 조회할 사용자의 고유 식별자
 * @param {Object} [options] 추가 조회 옵션
 * @param {boolean} [options.includeDetail=false] 상세 정보 포함 여부
 * @returns {Promise<Object>} 조회된 사용자 프로필 객체
 *
 * @async
 */
async function fetchUserProfile(userId, options = {}) {
  const { includeDetail = false } = options;
  const response = await fetch(`/api/users/${userId}?detail=${includeDetail}`);
  if (!response.ok) {
    throw new Error(`사용자 조회 실패: HTTP ${response.status}`);
  }
  return await response.json();
}
```

#### 지양해야 할 패턴 (Bad - 주석 누락, @async 위치 위반, 매개변수 미기재)
```javascript
// 위반 1: 변수 JSDoc 주석 누락
const API_URL = "[https://api.example.com](https://api.example.com)";

// 위반 2: 클래스 설명 및 생성자 파라미터 JSDoc 부재
class OrderManager {
  constructor(db) {
    this.db = db;
  }

  // 위반 3: @param 누락, @returns 누락, @async 태그 위치 불량(공백 라인 없음)
  /**
   * 주문을 처리한다.
   * @param orderId
   * @async
   */
  async processOrder(orderId) {
    const order = await this.db.find(orderId);
    return order;
  }
}
```

## 4. 예외 및 주의사항 (Exceptions & Edge Cases)
- **익명 콜백 함수**: `Array.prototype.map`, `filter` 등 인라인으로 작성되는 단순 일회성 화살표 함수의 경우 JSDoc 작성을 생략할 수 있습니다. 단, 별도 변수로 분리 선언된 핸들러 함수에는 반드시 JSDoc을 작성하십시오.
- **인터페이스/타입 정의**: 복잡한 객체 파라미터는 `@typedef` 태그를 활용하여 파일 상단 또는 공통 타입 정의부에 선언하고 참조하십시오.

