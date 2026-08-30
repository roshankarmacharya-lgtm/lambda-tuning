# lambda-tuning
Lets go through a quick intro on this project. As we all dealth with Lambda in our application development, its tricky to know what is the best configuration what we can set for Lambda which gives us optimized result from configuration context. The optimal configuration should give us faster performance and cheaper cost (cheap meaning best cost here). This is where AWS Lambda Power Tuning comes handy which many of us are not aware of (at-least i was). 

AWS Lambda Power Tuning is a state machine powered by AWS Step Function that helps optimize lambda function for cost and performance in data driven way. This state machine is programming language agnostic and designed in such a way that its easy to use/deploy and fast to execute.

In this project, I have a simple lambda function written in python to create and get data from dynamodb (very light weight). This lambda has default configuration with 128 mb of memory. We will use AWS Lambda Power Tuning to analyze what is the best and optimal configuration and reconfigure it for laod testing. 

Lets go'




