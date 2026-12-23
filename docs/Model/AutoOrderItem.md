# # AutoOrderItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**add_ons** | [**\ultracart\v2\models\AutoOrderAddonItem[]**](AutoOrderAddonItem.md) | Array of addon objects instructing which items to add to auto order and how many times they should be added. | [optional]
**arbitrary_item_id** | **string** | Arbitrary item id that should be rebilled instead of the normal schedule | [optional]
**arbitrary_percentage_discount** | **float** | An arbitrary percentage discount to provide on future rebills | [optional]
**arbitrary_quantity** | **float** | Quantity to rebill.  When set, every rebill uses this quantity instead of original_quantity.  Set this field to change the quantity on an active auto order; the merchant auto order editor updates this same field.  Each rebill charges the unit price multiplied by this quantity. | [optional]
**arbitrary_schedule_days** | **int** | The number of days to rebill if the frequency is set to an arbitrary number of days | [optional]
**arbitrary_unit_cost** | **float** | Arbitrary unit cost that rebills of this item should occur at.  This is a price per unit.  Each rebill charges it multiplied by the rebill quantity (arbitrary_quantity, or original_quantity when arbitrary_quantity is null). | [optional]
**arbitrary_unit_cost_remaining_orders** | **int** | The number of rebills to give the arbitrary unit cost on before reverting to normal pricing. | [optional]
**auto_order_item_oid** | **int** | Primary key of AutoOrderItem | [optional]
**calculated_next_shipment_dts** | **string** | Calculated Date/time that this item is scheduled to rebill.  Will be null if no more shipments are going to occur on this item | [optional]
**cancel_dts** | **string** | Date/time this item was cancelled (companion to cancel_reason).  On update, null leaves the existing value unchanged; pass an empty string to clear it. | [optional]
**cancel_reason** | **string** | Reason this item was cancelled, captured when the item was cancelled by the customer or merchant.  On update, null leaves the existing value unchanged; pass an empty string to clear it. | [optional]
**first_order_dts** | **string** | Date/time of the first order of this item.  Null if item added to auto order and has not been rebilled yet. | [optional]
**frequency** | **string** | Frequency of the rebill if not a fixed schedule | [optional]
**future_schedules** | [**\ultracart\v2\models\AutoOrderItemFutureSchedule[]**](AutoOrderItemFutureSchedule.md) | The future rebill schedule for this item up to the next ten rebills | [optional]
**last_order_dts** | **string** | Date/time of the last order of this item | [optional]
**life_time_value** | **float** | The life time value of this item including the original purchase | [optional]
**next_item_id** | **string** | Calculated next item id | [optional]
**next_preshipment_notice_dts** | **string** | The date/time of when the next pre-shipment notice should be sent | [optional]
**next_shipment_dts** | **string** | Date/time that this item is scheduled to rebill | [optional]
**no_order_after_dts** | **string** | Date/time after which no additional rebills of this item should occur.  A future value means the item is scheduled to end; a value now or in the past means it has ended (calculated_next_shipment_dts is then null).  On update this field is always written from the request, so send the current value back to keep it, or null to withdraw a scheduled cancellation (fires auto_order_item_reactivate). | [optional]
**number_of_rebills** | **int** | The number of times this item has rebilled | [optional]
**options** | [**\ultracart\v2\models\AutoOrderItemOption[]**](AutoOrderItemOption.md) | Options associated with this item | [optional]
**original_item_id** | **string** | The original item id purchased.  This item controls scheduling.  If you wish to modify a schedule, for example, from monthly to yearly, change this item from your monthly item to your yearly item, and then change the next_shipment_dts to your desired date. | [optional]
**original_quantity** | **float** | The quantity purchased on the original order.  Rebills use this quantity only when arbitrary_quantity is null.  To change the quantity on future rebills, set arbitrary_quantity instead. | [optional]
**paused** | **bool** | True if paused.  This field is an object instead of a primitive for backwards compatibility. | [optional]
**paypal_payer_id** | **string** | The PayPal Payer ID tied to this item | [optional]
**paypal_recurring_payment_profile_id** | **string** | The PayPal Profile ID tied to this item | [optional]
**preshipment_notice_sent** | **bool** | True if the preshipment notice associated with the next rebill has been sent | [optional]
**properties** | [**\ultracart\v2\models\AutoOrderProperty[]**](AutoOrderProperty.md) | Array of property objects | [optional]
**rebill_value** | **float** | The value of the rebills of this item | [optional]
**remaining_repeat_count** | **int** | Legacy field.  Rebills no longer stop when this reaches zero.  To end an item after a number of rebills, set no_order_after_dts to a time after the last rebill you want (see future_schedules). | [optional]
**simple_schedule** | [**\ultracart\v2\models\AutoOrderItemSimpleSchedule**](AutoOrderItemSimpleSchedule.md) |  | [optional]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
