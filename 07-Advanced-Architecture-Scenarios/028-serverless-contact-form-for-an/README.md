# AWS Architecture Scenario #028
## Serverless Contact Form for an S3 Static Website with API Gateway, AWS Lambda, and Amazon SNS

**Topics:** Amazon S3, Amazon API Gateway, AWS Lambda, Amazon SNS, Serverless, Cost Optimization
**Difficulty:** Beginner

---

## 1. Real-World Business Problem

A company uses Amazon S3 to host its static website and wants to add a contact form to the webpage.

- The contact form will have dynamic server-side components where users enter their name, email address, phone number, and message.
- The company expects fewer than 100 site visits each month.
- The company must be notified by email when a customer fills out the form.
- The solution must be the most cost-effective.

**Business challenge:** How can a static website get a dynamic contact form with email notifications, at near-zero cost for very low traffic?

---

## 2. Requirements Analysis

| Requirement | AWS Capability |
|---|---|
| Static website stays on S3 | Amazon S3 static website hosting |
| Dynamic server-side contact form | Amazon API Gateway endpoint backed by an AWS Lambda function that returns the form |
| Process form submissions | A second AWS Lambda function behind API Gateway |
| Email the company when the form is filled out | Amazon SNS topic with an email subscription |
| Fewer than 100 visits each month | Pay-per-use services with no idle cost |
| Most cost-effective | Serverless, no servers or containers running all month |

---

## 3. Architecture

![Architecture diagram](architecture.png)


### Architecture Flow

The architecture sits in the AWS Cloud, in one Region (us-east-1).

1. Visitors load the static website from Amazon S3.
2. The page calls an Amazon API Gateway endpoint to load the contact form.
3. API Gateway invokes an AWS Lambda function that returns the form.
4. The visitor fills in the form and submits it to API Gateway.
5. API Gateway invokes a second Lambda function, which publishes a message to an Amazon SNS topic.
6. SNS sends an email to the company.

---

## 4. Recommended AWS Solution

The architecture uses:

- **Amazon S3:** Hosts the static website.
- **Amazon API Gateway:** Provides the endpoint for the contact form.
- **AWS Lambda (form):** Returns the dynamic contact form.
- **AWS Lambda (submission):** Handles the submitted form and publishes to SNS.
- **Amazon SNS:** Sends the email notification to the company.

### How the Services Work Together

- **Step 1 – Host:** S3 serves the static pages.
- **Step 2 – Load:** API Gateway and Lambda return the contact form.
- **Step 3 – Submit:** The form data goes through API Gateway to a second Lambda function.
- **Step 4 – Notify:** The function publishes to SNS, which emails the company.

---

## 5. AWS Services to Remember

| AWS Service | Main Responsibility |
|---|---|
| Amazon S3 | Static website hosting |
| Amazon API Gateway | Managed HTTP endpoint for the form |
| AWS Lambda | Runs the form code with no servers, billed per request |
| Amazon SNS | Sends email notifications |
| Amazon SQS | Queues messages, does not deliver email to people |
| Amazon SES | Sends email, but needs more setup for a notification like this |

---

## 6. Why We Should Not Think About the Other Options

- **ECS + SES with a third-party email provider:** Containers run all month for fewer than 100 visits, and connecting SES to a third-party provider adds cost and complexity.
- **AWS Amplify Hosting + server-side scripting + SQS:** SQS holds messages for applications to read and does not deliver an email to the company, and moving the whole site adds work.
- **EC2 Windows Server with IIS + client-side scripting + WorkMail:** An always-on Windows instance and a mail service cost far more than needed, and client-side scripting does not provide server-side components.

---

## 7. Takeaways

Remember these relationships:

- **Dynamic content on a static site at very low traffic:** API Gateway with AWS Lambda.
- **Email notification from a workload:** Amazon SNS with an email subscription.
- **Lowest cost for low usage:** Serverless, pay-per-use services.
- **SQS:** Queues messages, it is not a way to email people.
- **S3 static site + contact form + email alerts at the lowest cost:** S3, API Gateway, Lambda, and SNS.
