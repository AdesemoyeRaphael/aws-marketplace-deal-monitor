# Merchant Marketplace Deal Monitor (AWS Lambda)

A serverless monitor that checks [The Merchant Marketplace](https://merchantmarketplace.com/marketplace) on a schedule. When new funding deals appear, it sends a WhatsApp alert, so you hear about each deal within the hour instead of having to check the site by hand.

**Stack:** Python · AWS Lambda · DynamoDB · CloudWatch Events · Twilio WhatsApp API

---

## How it works

```mermaid
flowchart LR
    A[CloudWatch Events<br/>hourly schedule] --> B[Lambda]
    B --> C[Marketplace deals API]
    C --> B
    B --> D{Deal ID already<br/>in DynamoDB?}
    D -- no --> E[Send WhatsApp alert<br/>via Twilio]
    E --> F[Store new deals<br/>in DynamoDB]
    D -- yes --> G[Skip]
    F --> H{Table over<br/>100k records?}
    H -- yes --> I[Delete oldest records]
```

1. **Fetch.** CloudWatch Events triggers the Lambda, which calls the marketplace's deals API (the JSON endpoint behind the site) for the latest listings.
2. **Dedupe.** Each deal ID is checked against DynamoDB, so you're only alerted about deals you haven't seen before.
3. **Alert.** New deals go out in a single WhatsApp message that lists their names.
4. **Persist.** New deals are batch-written to DynamoDB with the date they were seen.
5. **Self-clean.** Once the table passes 100,000 records, the oldest are deleted, which keeps storage and scan costs flat.
6. **Fail loudly.** If any step fails, the error is logged to CloudWatch and a WhatsApp alert goes out, so a broken run never goes unnoticed.

## Challenges & how I solved them

| Challenge | Solution |
|---|---|
| Rendering the site in a browser is slow and fragile | Called the JSON API the site itself uses, which is faster, cheaper and more stable than parsing HTML |
| Avoiding repeat alerts for the same deal | Stored seen deal IDs in DynamoDB and checked each new deal against them |
| Storage growing without limit | Automatic cleanup of the oldest records past 100k items |
| No server to maintain | Fully serverless: Lambda plus a CloudWatch schedule, so it costs almost nothing at hourly runs |
| Silent failures | Errors trigger a WhatsApp alert as well as CloudWatch logs |

## Sample alert

```
2 new deal(s) on The Merchant Marketplace:
- Deal A
- Deal B
```

## Environment variables

| Variable | Description |
|---|---|
| `TABLE_NAME` | DynamoDB table name (partition key `id`, sort key `name`) |
| `ACCOUNT_SID` | Twilio Account SID |
| `AUTH_TOKEN` | Twilio Auth Token |
| `RECEIVER_NUMBER` | WhatsApp number to alert, e.g. `whatsapp:+234...` |
| `SENDER_NUMBER` | Twilio WhatsApp sender, e.g. `whatsapp:+1...` |

The AWS region is read from Lambda's built-in `AWS_REGION`.

## Deploy

```bash
git clone https://github.com/AdesemoyeRaphael/aws-marketplace-deal-monitor.git
cd aws-marketplace-deal-monitor
pip install -r requirements.txt -t package/
cp src/lambda_handler.py package/
cd package && zip -r ../deployment.zip .
```

1. Create a DynamoDB table with partition key `id` (String) and sort key `name` (String).
2. Create a Lambda function (Python 3.12), upload `deployment.zip`, and set the handler to `lambda_handler.lambda_handler`.
3. Add the environment variables above, and give the Lambda role DynamoDB read/write and `DescribeTable` permissions.
4. Add a CloudWatch Events (EventBridge) rule, e.g. `rate(1 hour)`, to trigger the function.

## Project structure

```
src/
└── lambda_handler.py   # fetch → dedupe → alert → store → cleanup
requirements.txt
```
