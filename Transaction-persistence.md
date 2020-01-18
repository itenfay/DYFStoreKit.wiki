
`DYFStoreKit` provides two optional reference implementations for storing transactions in the Keychain(`DYFStoreKeychainPersistence`) or in `NSUserDefaults`(`DYFStoreUserDefaultsPersistence`). 

For example:

### Store transaction

```
NSURL *receiptURL = DYFStore.receiptURL;
NSData *data = [NSData dataWithContentsOfURL:receiptURL];
if (!data || data.length == 0) {
    [self refreshReceipt];
    return;
}

DYFStoreNotificationInfo *info = self.purchaseInfo;
DYFStore *store = DYFStore.defaultStore;
DYFStoreKeychainPersistence *persister = store.keychainPersister;

DYFStoreTransaction *transaction = [[DYFStoreTransaction alloc] init];
transaction.productIdentifier = info.productIdentifier;

if (info.state == DYFStorePurchaseStateSucceeded) {
    transaction.state = DYFStoreTransactionStatePurchased;
} else if (info.state == DYFStorePurchaseStateRestored) {
    transaction.state = DYFStoreTransactionStateRestored;
    transaction.originalTransactionTimestamp = info.originalTransactionDate.timestamp;
    transaction.originalTransactionIdentifier = info.originalTransactionIdentifier;
}

transaction.transactionTimestamp = info.transactionDate.timestamp;
transaction.transactionIdentifier = info.transactionIdentifier;
transaction.transactionReceipt = data.base64EncodedString;
[persister storeTransaction:transaction];

// Makes the backup data.
DYFStoreUserDefaultsPersistence *uPersister = [[DYFStoreUserDefaultsPersistence alloc] init];
if (![uPersister containsTransaction:info.transactionIdentifier]) {
    [uPersister storeTransaction:transaction];
}

[self verifyReceipt:data];
```

### Remove transaction

```
dispatch_time_t time = dispatch_time(DISPATCH_TIME_NOW, (int64_t)(1.5 * NSEC_PER_SEC));
dispatch_after(time, dispatch_get_main_queue(), ^{

    DYFStoreNotificationInfo *info = self.purchaseInfo;
    DYFStore *store = DYFStore.defaultStore;
    DYFStoreKeychainPersistence *persister = store.keychainPersister;

    if (info.state == DYFStorePurchaseStateRestored) {
        SKPaymentTransaction *transaction = [store extractRestoredTransaction:info.transactionIdentifier];
        [store finishTransaction:transaction];

        [persister removeTransaction:info.originalTransactionIdentifier];
    } else {

        [store finishTransaction:transaction];
    }

    [persister removeTransaction:info.transactionIdentifier];
});
```
