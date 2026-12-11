# AWS Architecture Scenario #065
## Decoupled Video Transcoding with Free and Paid Tiers Using Amazon SQS, Auto Scaling and Amazon S3

**Topics:** Amazon S3, Amazon SQS, EC2 Auto Scaling, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon SES
**Difficulty:** Advanced

---

## 1. Real-World Business Problem

A company needs a solution for a web-based video transcoding application.

- The application has a free tier and a paid tier, and the paid tier guarantees priority service.
- The uploaded and transcoded videos must be stored in highly scalable and durable storage.
- The application tiers must be decoupled.
- The front end must be scalable and handle traffic spikes within a few seconds.
- The paid tier backend must scale based on the number of jobs waiting to be processed.
- The free and paid tiers should have separate backends.
- The solution must need minimal ongoing overhead.
- Users must be notified by email when their jobs are completed.

**Business challenge:** How can one application serve two tiers of users, give the paid tier priority, and scale each backend on its own, while staying decoupled and easy to run?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Highly scalable and durable video storage | Amazon S3 |
| Front end that handles spikes in seconds | Amazon CloudFront, Amazon S3 static content, Amazon API Gateway and AWS Lambda |
| Decoupled application tiers | Amazon SQS queues between the front end and the backends |
| Separate backends for the free and paid tiers | One queue and one Auto Scaling group per tier |
| Priority service for the paid tier | Dedicated paid backend that scales on its own queue |
| Paid backend scales on the jobs waiting | Auto Scaling policy based on the number of messages in the paid queue |
| Email when a job is completed | S3 event that invokes a Lambda function, which sends the email with Amazon SES |
| Minimal ongoing overhead | Managed and serverless services wherever possible |

---

## 3. Architecture

![Architecture diagram](architecture.png)

### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1). The transcoding backends run in a VPC, and the other services are regional managed services.

1. The users load the web application from Amazon CloudFront, which serves the static front end from an Amazon S3 bucket.
2. The users upload their videos to Amazon S3, and submit a transcoding job through Amazon API Gateway.
3. API Gateway invokes an AWS Lambda function that works as the job router.
4. The router sends each job to an Amazon SQS queue: the paid queue for paid users and the free queue for free users.
5. The paid backend, an EC2 Auto Scaling group, polls the paid queue and transcodes the videos. It scales with the number of jobs in the paid queue.
6. The free backend, a separate Auto Scaling group, polls the free queue and does the same for the free tier.
7. Each backend reads the original video from Amazon S3 and writes the transcoded video back to Amazon S3.
8. The new transcoded video in S3 triggers a Lambda function.
9. The function sends an email to the user with Amazon SES, to tell them the job is complete.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon CloudFront and Amazon S3 (static front end):** Scalable, fast delivery of the web application.
- **Amazon API Gateway and AWS Lambda:** Serverless front end that scales in seconds and routes the jobs.
- **Two Amazon SQS queues:** Decouple the front end from the backends and keep the tiers apart.
- **Two EC2 Auto Scaling groups:** Separate paid and free transcoding backends.
- **Amazon S3 (videos):** Durable storage for the uploaded and transcoded videos.
- **AWS Lambda and Amazon SES:** Email notification when a job is complete.

### How the Services Work Together

- **Step 1 – Front end:** Serve the web application with CloudFront and S3, and take requests with API Gateway and Lambda.
- **Step 2 – Queue:** Send paid jobs and free jobs to separate SQS queues.
- **Step 3 – Transcode:** Use a separate Auto Scaling group per queue, and scale the paid group on the number of waiting jobs.
- **Step 4 – Store:** Keep the uploaded and transcoded videos in Amazon S3.
- **Step 5 – Notify:** Trigger a Lambda function from S3 that sends the completion email with Amazon SES.

> **Note:** AWS Elemental MediaConvert is a managed transcoding service that can replace the EC2 backends and lower the overhead even more. The queue-based design above matches the requirement to scale on the number of jobs awaiting.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Durable storage for videos and the static front end |
| Amazon CloudFront | Global, scalable delivery of the front end |
| Amazon API Gateway and AWS Lambda | Serverless front end and job router |
| Amazon SQS | Decouples the tiers and holds the jobs |
| EC2 Auto Scaling | Scales each transcoding backend |
| Amazon SES | Sends the completion email to users |
| Amazon SNS | Notifications to subscribed topics, less suited to emailing individual users |
| AWS Elemental MediaConvert | Managed transcoding service, an alternative to the EC2 backends |

---

## 6. Why We Should Not Think About the Other Options

- **One shared queue and one backend for both tiers:** It cannot guarantee priority to the paid tier, and it does not give separate backends.
- **A front end on EC2 instances behind a load balancer:** It does not absorb spikes in a few seconds and needs more management than a serverless front end.
- **Lambda functions that transcode the videos:** Lambda has a 15-minute limit per run, which long videos can exceed.
- **Storing the videos on EBS or EFS:** It does not match the durability and scale of Amazon S3, and costs more.
- **Direct calls from the front end to the backend, with no queue:** The tiers would be coupled, and spikes could overload the backend.

---

## 7. Takeaways

Remember these relationships:

- **Decoupled tiers:** Amazon SQS between the front end and the backends.
- **Separate backends per tier:** One queue and one Auto Scaling group for each.
- **Scale on the work waiting:** Auto Scaling policy based on the number of messages in the queue.
- **Durable, scalable video storage:** Amazon S3.
- **Front end that handles spikes:** CloudFront, S3, API Gateway and Lambda.
- **Email to many users:** Amazon SES.
