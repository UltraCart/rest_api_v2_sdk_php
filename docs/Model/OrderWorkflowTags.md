# # OrderWorkflowTags

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**accounts_receivable_tags** | [**\ultracart\v2\models\OrderTag[]**](OrderTag.md) | Accounts receivable tags.  While the order is in accounts receivable the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the accounts receivable tags screen. | [optional]
**hold_tags** | [**\ultracart\v2\models\OrderTag[]**](OrderTag.md) | Hold tags.  While the order is in hold the built-in tags (Bad Transaction, High Fraud Score, Test Order, Capture Authorization) are included.  Built-in tags are ignored on update.  At most one other tag may be specified and it must be configured on the hold tags screen. | [optional]
**preorder_tags** | [**\ultracart\v2\models\OrderTag[]**](OrderTag.md) | Preorder tags.  At most one tag may be specified and it must be configured on the preorder tags screen. | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
