To get the balance info of an account:

```Java
linkedBrokerAccount.refreshBalance(new TradeItCallback<TradeItLinkedBrokerAccountParcelable>() {
    @Override
    public void onSuccess(TradeItLinkedBrokerAccountParcelable linkedBrokerAccount) {
        // refreshes balance successful, to get the balance:
        linkedBrokerAccount.getBalance()
    }
    @Override
    public void onError(TradeItErrorResult error) {
       // an error occured
    }
}
```

### Portfolio positions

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

```