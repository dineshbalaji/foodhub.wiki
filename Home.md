# Online food ordering - Backend system
_(**Tech stack:** NodeJS with typescript and AWS dynamoDB for data persistence.)_

The system facilitates customer and restaurant owner registration, login, adding and removing menu items by the restaurant owner, listing menu items, adding and removing items in the customer's cart, placing orders from cart items, and viewing order history.

To facilitate those features, DynamoDB [vertical partitioning](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-blocks.html#data-modeling-blocks-vertical-partitioning) is used to support multi-entity management (User, MenuItem, OrderInfo, CartItem, etc.) in a single DynamoDB table called "foodhub." The system also utilizes a couple of Global Secondary Indexes (GSI) to access orders by customerId and retrieve all menu items from each restaurant.

![foodhub table](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/table/fh-table.png)

### Quick source code walkthrough

Business use cases are separated into the [components](https://github.com/dineshbalaji/foodhub/tree/main/src/components) folder, while shared functionality is placed in the [lib](https://github.com/dineshbalaji/foodhub/tree/main/src/lib) folder. Each components has below entires 

* **Command class file**  - is used to produce DynamoDB command input objects in a declarative manner. For example, the _[orderItem.add()](https://github.com/dineshbalaji/foodhub/blob/main/src/components/order/order-command.ts#L19)_ method returns a [PutItemCommandInput](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-client-dynamodb/Interface/PutItemCommandInput/) object. Similarly it also converts [PutItemCommandOutput](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-client-dynamodb/Interface/PutItemCommandOutput/) to a plain object using [getObjectFromAttributeMap](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/foodhub-command.ts#L43C5-L43C30). Each command class extends with [FoodHubCommand](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/foodhub-command.ts#L13) class.

* **Entity class file**  - is used to execute commands by dynamoClient.send request and handling exceptions.

* **Controller class file**  - between entity and express routes and handling request/response validations.

* **Route class file**  - manage express route handlers.

* **Modal class file**  - manage required types and models.

### _Lib_
* **[JWT Auth Token file](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/jwt-auth-token.ts)** - to create JWT token and express middleware method to guard routes and attach userName and sessionId in each request
* **[FoodHubCommand class](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/foodhub-command.ts)** - The abstract base class for command classes manages the table's hashKey, rangeKey, and entities.

## Data model
**UserInfo** - data is inserted during registration and `type:1 - customer and type:2 - restaurant owner`
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/UserInfo.png)
**Menu items** - data is inserted by the restaurant owner `PK - rest#{restaurantId}, SK - menu#{menuId}#{restaurantId}`
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/MenuItem.png)
**Cart items** - `PK - user#{userId}, SK - cart#{menuItemId}`
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/CartItem.png)
**Order Info** - Order-related basic information includes the customer who placed the order (userId) and the order status 
`PK - order#{orderId}, SK - Info`
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/orderInfo.png)
**Order Item** - During order placement, the orderId is mapped with the menuId and menu details 
`PK - order#{orderId}, SK - {menuId}` 
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/orderItem.png)
**User Session** - user session management with time to live(TTL)
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/entity/UserSession.png)
 
## API request/response
**Restaurant owner registration_** - _Todo: register with restaurant id_
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/registerOwner.png)
**Restaurant owner logged in and a JWT token will be generated**
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/restLogin.png)
**Add menu item by owner token** - _Todo: restId from the token needs to be used to add menu items_
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/addMenu.png)
**Customer registration** 
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/registerCustomer.png)
**Customer owner logged in** - a JWT token(& user session) will be generated
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/customerLogin.png)
**List menu item** - _across all restaurant_
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/menuAll.png)
**Add menu item to user cart**
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/addToCart.png)
**List cart items**
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/cartList.png)
**Place order from cart item**
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/orderplacement.png)
**Order history**
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/orderhistory.png)
**list cart items** -empty cart after placed orders
![](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/api_test_screenshorts/emptyCartList.png)




   

 
