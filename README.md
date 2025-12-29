🚀 AWS Text-to-Speech Web Application

A serverless Text-to-Speech web application built using AWS services that converts user-provided text into natural-sounding speech using Amazon Polly.

📌 Project Overview

This project demonstrates how to build a scalable, serverless text-to-speech application using AWS managed services. Users input text through a web interface, which is processed by an API Gateway and AWS Lambda function. The resulting speech audio is generated using Amazon Polly and stored in Amazon S3 for playback.




🧱 Architecture Overview

Flow:

User enters text in the frontend UI

Frontend sends request to API Gateway

API Gateway triggers AWS Lambda

Lambda calls Amazon Polly to generate speech

Audio file is saved in Amazon S3

URL to audio file is returned to frontend



🧰 Technologies Used

Amazon API Gateway (HTTP API)

AWS Lambda (Python)

Amazon Polly

Amazon S3

IAM Roles & Policies

HTML, CSS, JavaScript

AWS CloudWatch (Logs & Monitoring)



🔐 Security Features

IAM role with least-privilege permissions

Public access disabled on S3 (object access via signed URLs)

No credentials exposed in frontend
