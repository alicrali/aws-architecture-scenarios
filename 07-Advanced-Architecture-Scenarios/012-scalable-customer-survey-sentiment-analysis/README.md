# AWS Architecture Scenario #012
## Scalable Customer Survey Sentiment Analysis with API Gateway, SQS, Lambda and Amazon Comprehend

**Topics:** Amazon API Gateway, Amazon SQS, AWS Lambda, Amazon Comprehend, Amazon DynamoDB TTL
**Difficulty:** Intermediate

---

## 1. Real-World Business Problem

A company tracks customer satisfaction with surveys hosted on its website.

- The surveys sometimes reach thousands of customers every hour.
- Survey results are sent in email messages, and employees review them manually to assess customer sentiment.
- The company wants to automate the customer survey process.
- Survey results must be available for the previous 12 months.
- The solution must be the most scalable one.

**Business challenge:** How can survey results be collected, analyzed for sentiment, and kept for 12 months automatically, even when thousands of surveys arrive in an hour?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Receive survey results from the website | Amazon API Gateway endpoint |
| Handle spikes of thousands of surveys per hour | Amazon SQS queue that buffers the messages |
| Automatic processing | AWS Lambda function that polls the queue |
| Sentiment analysis of survey text | Amazon Comprehend |
| Store the results | Amazon DynamoDB table |
| Keep the results for 12 months | DynamoDB TTL set to 365 days in the future |
| Most scalable | Fully managed, serverless services |
| Monitoring | Amazon CloudWatch |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. The customer survey website sends the survey results to an Amazon API Gateway endpoint.
2. API Gateway places each result in an Amazon SQS queue.
3. The queue stores the messages and absorbs spikes in traffic.
4. An AWS Lambda function polls the queue and reads the survey results.
5. The Lambda function calls Amazon Comprehend to analyze the sentiment.
6. The Lambda function saves the results to an Amazon DynamoDB table with a TTL of 365 days in the future.
7. DynamoDB deletes the records automatically when the TTL expires.
8. Amazon CloudWatch, in the Region, monitors the Lambda function.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon API Gateway:** Managed endpoint that receives the survey results.
- **Amazon SQS:** Queue that decouples the website from the processing.
- **AWS Lambda:** Serverless function that processes the messages.
- **Amazon Comprehend:** Natural language service for sentiment analysis.
- **Amazon DynamoDB with TTL:** Stores the results and removes them after 12 months.
- **Amazon CloudWatch:** Monitoring and alerting.

### How the Services Work Together

- **Step 1 – Receive:** API Gateway accepts the survey results from the website.
- **Step 2 – Queue:** API Gateway sends each result to the SQS queue.
- **Step 3 – Process:** A Lambda function polls the queue.
- **Step 4 – Analyze:** The function calls Amazon Comprehend for sentiment analysis.
- **Step 5 – Store:** The function saves the results to DynamoDB with a 365-day TTL.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon API Gateway | Managed API endpoint that receives the data |
| Amazon SQS | Queue that buffers messages and decouples components |
| AWS Lambda | Serverless processing of each message |
| Amazon Comprehend | Sentiment analysis of text |
| Amazon DynamoDB | Scalable NoSQL storage with TTL for automatic expiry |
| Amazon Rekognition | Analysis of images and video, not text sentiment |
| Amazon Lex | Conversational chatbots, not sentiment analysis |
| Amazon CloudWatch | Monitoring and alerting |

---

## 6. Why We Should Not Think About the Other Options

- **API on a single EC2 instance:** It is not the most scalable choice. One instance is a bottleneck and a single point of failure, and it needs capacity management during spikes.
- **S3 + Lambda + Amazon Rekognition:** Rekognition analyzes images and video, not the sentiment of text, so it cannot do the sentiment analysis.
- **API Gateway + SQS + Lambda + Amazon Lex:** Lex builds conversational interfaces such as chatbots, and it is not a sentiment analysis service.

---

## 7. Takeaways

Remember these relationships:

- **Sentiment analysis of text:** Amazon Comprehend.
- **Image and video analysis:** Amazon Rekognition.
- **Chatbots and conversational interfaces:** Amazon Lex.
- **Spiky traffic:** API Gateway with an SQS queue in front of Lambda.
- **Keep data for a fixed period:** DynamoDB TTL, or S3 lifecycle rules for objects.
- **Single EC2 instance API:** A bottleneck that is not the most scalable design.
- **Thousands of surveys per hour + sentiment + 12 months of results:** API Gateway, SQS, Lambda, Amazon Comprehend, and DynamoDB with a 365-day TTL.
