To get the orders status of an account:

```Java
linkedBrokerAccount.refreshOrdersStatus(new TradeItCallback<List<TradeItOrderStatusParcelable>>() {
    @Override
    public void onSuccess(List<TradeItOrderStatusParcelable> orderStatusDetailsList) {
        // successfully fetched orders status
    }
    
    @Override
    public void onError(TradeItErrorResult error) {
        // an error occured
    }
});
```

Cancel an order:
```Java
linkedBrokerAccount.cancelOrder(orderNumber, new TradeItCallback<TradeItOrderStatusParcelable>() {
    @Override
    public void onSuccess(TradeItOrderStatusParcelable orderStatusParcelable) {
        //Successfully canceled the order
    }

    @Override
    public void onError(TradeItErrorResult error) {
        // Error
    }
});

```