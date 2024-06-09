# Online food delivery POC application
_(**Tech stack:** NodeJS with typescript and AWS dynamoDB for data persistence.)_

Application facilitate to do customer/restaurant owner registration, login, add/remove menu by restaurant owner, list the menu items, add/remove items to customer cart and place order from cart items, viewing order history. 


To facilitate those features, dynamoDB [vertical partitioning data modeling](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/data-modeling-blocks.html#data-modeling-blocks-vertical-partitioning) used to support multiple entity management(User, MenuItem, OrderInfo,CartItem...) in single dynamoDB Table(called foodhub) with couple tableIndex(GSI) to access orders by customerId or access all menuItems each restaurants. 
 
