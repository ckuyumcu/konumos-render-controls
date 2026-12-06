# Which PDF would you send to a client?

Two PDFs came from the same reporting URL. Between captures, the publisher updated the report. Can you tell which file is current before you send it?

[Try the 30-second PDF check in English](https://konumos.com/try/?lang=en&utm_source=github&utm_medium=referral&utm_campaign=pdf_freshness) · [Türkçe dene](https://konumos.com/try/?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=pdf_freshness)

Open either two-page file, compare its printed revision with the publisher's revision, and choose. You can see the answer without creating an account.

## What we measured

This repository contains synthetic PNG and PDF freshness controls for the Konumos rendering benchmark. Across three controlled report updates, reusing the previous render link returned the previous file in all six checks. Requesting a new capture with a fresh key returned the current revision in all six. On twenty public URLs, we found no reproducible content error we could attribute to Urlbox.

For teams that automate client reporting, the practical check is to put the report revision in the document and compare it with the expected revision before delivery.
