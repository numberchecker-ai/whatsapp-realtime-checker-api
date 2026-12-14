# WhatsApp Real-time Checker API | NumberChecker

Real-time describes when the check runs. NumberChecker still processes a file asynchronously and delivers the results as a CSV.

[Product overview](https://numberchecker.ai/products/whatsapp-realtime-checker) · [API reference](https://docs.numberchecker.ai/whatsapp-advanced-checker) · [Pricing](https://numberchecker.ai/pricing)

## How does this differ from the standard check?

The [standard checker](https://github.com/numberchecker-ai/whatsapp-checker-api) and Real-time Checker use the same two export column names. Keep the product name and task ID alongside the downloaded file so you can tell the exports apart.

A registration result does not indicate recent activity, message delivery or permission to contact someone. Keep missing and failed results separate from confirmed negative results.

## [Sample export](sample-result.csv)

```csv
number,activated
+12025550101,yes
+12025550102,no
```

These rows are fictional. Use authorized data only and keep result files private. Download the file within 60 days of task creation. An expired task returns HTTP 410 without a download link.
