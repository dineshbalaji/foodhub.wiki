# Online food delivery POC application
_(**Tech stack:** NodeJS with typescript and AWS dynamoDB for data persistence.)_

Application facilitate to do customer/restaurant owner registration, login, add/remove menu by restaurant owner, list the menu items, add/remove items to customer cart and place order from cart items, viewing order history. 


To facilitate those features, dynamoDB [vertical partitioning data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-blocks.html#data-modeling-blocks-vertical-partitioning) used to support multi entity management(User, MenuItem, OrderInfo,CartItem...) in single dynamoDB Table(called foodhub) with couple Indexes(GSI) to access orders by customerId or get all menu items from each restaurant. 

![foodhub table](https://github.com/dineshbalaji/foodhub/blob/main/docs/img/table/fh-table.png)

### Short source code walkthrough

Business use cases are separated into the [components](https://github.com/dineshbalaji/foodhub/tree/main/src/components) folder, while shared functionality is placed in the [lib](https://github.com/dineshbalaji/foodhub/tree/main/src/lib) folder. Each components below entires 

* **command class file**  - This file is used to produce DynamoDB command input objects in a declarative manner. for example, _[orderItem.add()](https://github.com/dineshbalaji/foodhub/blob/main/src/components/order/order-command.ts#L19)_ method return [PutItemCommandInput](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-client-dynamodb/Interface/PutItemCommandInput/), similarly it also transfer [PutItemCommandOutput](https://docs.aws.amazon.com/AWSJavaScriptSDK/v3/latest/Package/-aws-sdk-client-dynamodb/Interface/PutItemCommandOutput/) to plain object. refer [getObjectFromAttributeMap](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/foodhub-command.ts#L43C5-L43C30). Each command classes are extend with [FoodHubCommand](https://github.com/dineshbalaji/foodhub/blob/main/src/lib/foodhub-command.ts#L13)
   

 
