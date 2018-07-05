Welcome to the vipps-ecom-api wiki!

# FAQ

## Why does the order get "Reserved" but not "Captured" at the same time?
The normal flow for an eCom transaction requires the merchant to confirm that the merchandise is packed and ready to be shipped to the customer before the merchant can charge the customer for the order. This requirement is handled in our flow by initially making a reservation on the customer account. This guarantees that the money will be available for a "Capture" by the merchant for 5 days. 

## Can I do a direct-capture instead of reserve-capture?
In some instances a merchant might have products that will not need to go through the normal reserve-capture process and would like to do direct-capture on the orders initiated by them. We do offer this functionality but you will have to contact us for an evaluation of your products before we enable this for you. See the main GitHub page for Vipps contact information, etc: https://github.com/vippsas