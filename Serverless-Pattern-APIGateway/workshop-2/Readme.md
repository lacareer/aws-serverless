# See the new implemetation and new resource for websockek that simplies the code using the link: https://aws.amazon.com/about-aws/whats-new/2026/05/aws-sam-websocket-apis-api-gateway/

# Same code is found in: https://builder.aws.com/content/3DJbvXToBzrGeyakcMDIzv4kLKz/modern-container-builds-and-websocket-apis-come-to-aws-sam

# Compare old way of websocket is in old-websocket.yaml and the new way is in new-websocket.yaml files in this directory

<!-- Welcome to WorkShop 2 -->

** Workshop was completed using us-east-1 region **

***https://catalog.us-east-1.prod.workshops.aws/workshops/5079f77b-4228-442e-baba-06a1065f67e1/en-US***

<!-- Workshop setup -->


Add the following files in ws-infra folder to an s3 bucket
    - shared-resources.yaml
    - module-1.yaml
    - module-3.yaml

Now, using the AWS console, go to CloudFormation, deploy the workshop infrastructure using template.yaml and give it the stack name: ws-aws-apigateway

OR

You can also deploy the individual template in the same order: shared-resources.yaml, module-1.yaml, and module-3.yaml with named stack being api-gateway-workshop-shared, api-gateway-workshop-functions, and api-gateway-workshop-vpc respectively



