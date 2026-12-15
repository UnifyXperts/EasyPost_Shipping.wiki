This page tells what data EasyPost Shipping uses, and where that data goes.

## The app runs on your site

EasyPost Shipping runs on your own ERPNext site. UnifyXperts does not host it, and does not get, keep or process any data from it.

## Data that the app moves

The app moves data only between your ERPNext site and EasyPost:

- **To EasyPost:** the pickup and delivery addresses, the names, phones and emails of the contacts, the parcels, the references of the order, the customs details of a Shipment to another country or to a US military address, and the carrier account of a customer who pays for shipping.
- **From EasyPost:** the rates, the labels, the tracking numbers and statuses, and the refund statuses.

EasyPost passes the label data to the carrier that you choose. The data stays in the database of your site, under your control.

## Secrets

The EasyPost API keys, the webhook secret and the customer account numbers are kept in Password fields of your site, which ERPNext stores encrypted. The EasyPost Log keeps each API call without the account numbers.

## Emails

When you turn on tracking emails, the app emails each customer the tracking of their Shipments, with the email account of your site.

## Contact

For a question about this policy, write to support@unifyxperts.com.

Last changed: December 15, 2026
