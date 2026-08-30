# lambda-tuning
Lets go through a quick intro on this project. As we all dealth with Lambda in our application development, its tricky to know what is the best configuration what we can set for Lambda which gives us optimized result from configuration context. The optimal configuration should give us faster performance and cheaper cost (cheap meaning best cost here). This is where ***AWS Lambda Power Tuning*** comes handy which many of us are not aware of (at-least i was). 

*AWS Lambda Power Tuning is a state machine powered by AWS Step Function that helps optimize lambda function for cost and performance in data driven way. This state machine is programming language agnostic and designed in such a way that its easy to use/deploy and fast to execute.*

In this project, I have a simple lambda function written in python to create and get data from dynamodb (very light weight). This lambda has default configuration with 128 mb of memory. We will use AWS Lambda Power Tuning to analyze what is the best and optimal configuration and reconfigure it for laod testing. 

**Lets go'**

Lets start with very basic Lambda here with default configuration (128 mb memory with no concurrancy) and deploy. (Assumption is that you know how to create lambda to read and write Dynamodb)
<img width="944" height="337" alt="Screenshot 2026-08-30 at 6 16 19 PM" src="https://github.com/user-attachments/assets/4d6e26f6-b80e-43f5-a2e7-e4e011d5a190" />

Now, lets quickly run a Load test. I am using Postman to see its performance with 10 virtual users and 5 minutes of test duration.
<img width="1524" height="507" alt="image" src="https://github.com/user-attachments/assets/8cadf19b-18dc-4b7a-aca8-ccdd2848ae47" />

***Not bad! We have average response time to be 209 ms.***

Question still remains, is this the best and optimal configuration for this Lambda? Now let run AWS Lambda Power Tuning and see the results. For this power tuning execution we are using following:  

*{
  "lambdaARN": "*** Lambda ARN",  
  "powerValues": [. 
    128,  
    256,  
    512,  
    1024. 
  ],  
  "num": 10,  
  "payload": {. 
    "operation": "list",  
    "tableName": "lambda-apigateway",  
    "payload": {}. 
  },  
  "parallelInvocation": true,  
  "strategy": "cost". 
}. *

***And here is the result:***

<img width="1886" height="857" alt="image" src="https://github.com/user-attachments/assets/eb1c0357-31fa-4be3-a380-73e2c2e0f9c3" />


Surprise!! The optimal cost and speed for this lambda when we increase its memory from 128 mb to 1024 mb. Lets validate in load test as well if we really gain speed. We will do the same load test that we did in POSTMAN earler.

<img width="1534" height="706" alt="image" src="https://github.com/user-attachments/assets/078e15c8-3c09-45ee-9e29-3761725e4f50" />

Average response time has gone from 209 ms to 49 ms. Yaay!!

My test result was simple. But for any result graph, we can easily analyze and identify the best case configuration for our lambda. Here are some other sample results:

<img width="825" height="445" alt="image" src="https://github.com/user-attachments/assets/848f719a-dfc0-4f7f-ba04-1e222e2023ee" />

<img width="825" height="445" alt="image" src="https://github.com/user-attachments/assets/0dbb93ae-8d0f-4aac-944b-e104bfb17615" />



## Takeaways:
- Lambda tuning is not just code optimization but the configurations too.
- AWS Lambda Power Tuning comes very handy to know what is the optimal configuration for our lambda. 
- AWS Pricing calculator also helps to verify these results. (This is not included in this project)
  

Useful Links:
https://serverlessrepo.aws.amazon.com/applications/arn:aws:serverlessrepo:us-east-1:451282441545:applications~aws-lambda-power-tuning






