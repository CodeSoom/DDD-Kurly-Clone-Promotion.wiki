## 주요 도메인

할인(Discount)<br>
쿠폰(Coupon)

<hr>

### 할인(Discount)
* `할인`을 `상품`에 등록할 수 있다. (Discounts can be registered on products)
    * `할인` 대상 `상품`을 정할 수 있다. (You can set a discount product)
    * `상품`에 `정률 할인`을 할 수 있다. (You can give a flat rate discount to the product.)
* `할인`은 `정률 할인 정책`을 가지고 있다.  (Discount has a flat rate discount policy)

### Attribute
Discount
| 속성 | 설명             | 관계 |
| ------- | --------- | -------- |
| id   | 할인의 식별자 |  |
| flatRate   | 정률(할인 비율) |  |
| productId | 상품의 식별자 |  |