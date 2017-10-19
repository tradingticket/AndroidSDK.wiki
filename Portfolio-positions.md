To get the portfolio positions of an account:

```Java
linkedBrokerAccount.refreshPositions(new TradeItCallback<List<TradeItPositionParcelable>>() {
    @Override
    public void onSuccess(List<TradeItPositionParcelable> positions) {
        // successfully fetched positions
    }
    
    @Override
    public void onError(TradeItErrorResult error) {
        // an error occured
    }
});
```