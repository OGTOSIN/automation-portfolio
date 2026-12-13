# PO Matching Agent

## Problem
Accounts payable has to check every supplier invoice against its approved purchase order. A mismatch that slips through means overpaying.

## How it works
1. A Make scenario compares each invoice with its purchase order, parsing the data as JSON and applying conditional logic.
2. The total is rebuilt from the line items and checked against the approved purchase order.
3. When they do not match, it creates a Gmail draft to the supplier that places payment on hold. It drafts and does not send.
4. Unreadable invoice images are retried through Cloudinary. The improvement comes from a tool, not from a prompt.
5. A second scenario takes a person's approval decision through a webhook.

## Example run
Test invoice: stated total 1,450. Total from the line items 1,200. Approved purchase order 1,200. The difference is 250, which is 20.8% over the approved amount. The agent created a payment on hold email draft.

## Links
PO Matching scenario: https://eu1.make.com/public/shared-scenario/E6oW6AaF1gw/a2-po-matching
Approval Handler scenario: https://eu1.make.com/public/shared-scenario/qoNDfY0oXCf/ap-3-approval-handler

## How to reuse
Import the blueprint, reconnect your own Google and Cloudinary accounts, and point it at your own purchase order data.
