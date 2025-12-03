# advance1

1) class diagram


+-----------------------------------+
|             User                  |
+-----------------------------------+
| - userId: int                     |
| - name: String                    |
| - role: String                    |
+-----------------------------------+
| + login(): boolean                |
+-----------------------------------+
      ▲        ▲          ▲
      |        |          |
  Customer   Staff     Admin
      |
      |
  Barista
      

+-----------------------------------+
|             Menu                  |
+-----------------------------------+
| - menuId: int                     |
| - name: String                    |
| - price: int                      |
| - category: String                |
| - stock: int                      |
+-----------------------------------+
| + updatePrice(): void             |
| + updateStock(): void             |
| + addMenu(): void                 |
| + deleteMenu(): void              |
+-----------------------------------+


+-----------------------------------+
|             Order                 |
+-----------------------------------+
| - orderId: int                    |
| - orderTime: Date                 |
| - status: String                  | //접수, 준비중, 완료
| - totalPrice: int                 |
+-----------------------------------+
| + addItem(): void                 |
| + changeStatus(): void            |
| + calculateTotal(): int           |
+-----------------------------------+
        1        1..*
        |---------|
        |         |
        v         v

+-----------------------------------+
|           OrderItem               |
+-----------------------------------+
| - itemId: int                     |
| - quantity: int                   |
| - option: String                  |
+-----------------------------------+
| + setQuantity(): void             |
| + setOption(): void               |
+-----------------------------------+
        |
        |
        v

+-----------------------------------+
|             Menu                  |
+-----------------------------------+


+-----------------------------------+
|            Payment                |
+-----------------------------------+
| - paymentId: int                  |
| - method: String                  | //카드/현금
| - amount: int                     |
| - status: String                  |
+-----------------------------------+
| + processPayment(): boolean       |
+-----------------------------------+
        ^
        |
        |1
        | 
        |1
+-----------------------------------+
|             Order                 |
+-----------------------------------+


+-----------------------------------+
|             Kiosk                 |
+-----------------------------------+
| + displayMenu(): void             |
| + createOrder(): Order            |
| + requestPayment(): boolean       |
+-----------------------------------+


+-----------------------------------+
|             POS                   |
+-----------------------------------+
| + selectMenu(): void              |
| + createOrder(): Order            |
| + processPayment(): boolean       |
+-----------------------------------+


+-----------------------------------+
|         BaristaScreen             |
+-----------------------------------+
| + showOrderList(): void           |
| + updateStatus(): void            |
+-----------------------------------+




2) Sequence Diagram


Customer        Kiosk       Order       OrderItem      Payment       BaristaScreen
   |             |            |            |             |              |
   |---start---->|            |            |             |              |
   |             |---displayMenu()-------->|             |              |
   |             |<--menuList--------------|             |              |
   |---selectMenu()------------------------>|            |              |
   |             |---createOrder()-------->|             |              |
   |             |            |---addItem()------------->|              |
   |             |            |<--itemAdded--------------|              |
   |             |---requestPayment()------------------------------->Payment
   |             |                          |---processPayment()---->| 
   |             |                          |<--success--------------|
   |             |---confirmOrder()-------->|             |              |
   |             |            |---changeStatus("접수")--------------->BaristaScreen
   |             |            |<--update OK---------------------------|
   |<---orderNumber---------------------------------------|           |





