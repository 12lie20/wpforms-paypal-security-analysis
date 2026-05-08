# WPForms Lite – PayPal Commerce Security Notes

## About this repo
This repo contains a simple security review of the PayPal Commerce webhook handling in WPForms Lite.

## What I looked at
I reviewed how PayPal webhook requests are processed inside the plugin and compared it with other payment integrations like Stripe.

## What I noticed
There is a difference in how webhook verification is handled between PayPal and other payment providers inside the same plugin.

## Report status
I reported this issue to the vendor and it was marked as **duplicate**, meaning it was already known or previously reported.

## Notes
No exploitation or real-world testing was performed. This is just a security analysis based on code review.

## Disclaimer
This is for educational and research purposes only.
