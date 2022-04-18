Users can clone this repo and run their own AWS servers; it's open source after all. But it can be a pain in the butt. I tried helping people to get it running on Reddit, and it was an uphill battle for people who don't program. So for people who want to use this service, but not be fussed with the technicals, they can run the service no *our* AWS account - for a service fee. 

To enable this, we'll use SST to provide a front-end / back-end that lets them:

* Create an account, add a credit card
* Select their AWS region (us-east-1, us-west-2, etc) to minimize latency
* Register their IP for port-forwarding to the VPC. They may share their account with friends too, who could add their own IP.
* Spin up an EC2 server. They can select the hardware, defaults to `g5.2xlarge`. It will create the server, show them the Windows password, and give them instructions:
  * Like: download Parsec here, use the Windows password shown to log in
  * Once you're in, download Oculus Home, Steam, etc. 
  * Keep the browser window up. When you close it, your EC2 server will be shut down (to save you money). 
* Take backups (EC2 Snapshots) of their server. Eg, maybe they want one server for VR and one for flat gaming. This lets them minimize each server's storage (say 512MB) and limit running software for performance gain.

We'll store user accounts in [Cognito](https://aws.amazon.com/cognito/), data in [DynamoDB](https://aws.amazon.com/dynamodb). We'll have a cron job that looks for inactive sessions to shut down the EC2 servers. We'll track a user's AWS usage via [allocation tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html). We'll track their usage, save something to DynamoDB, and then charge them at the end of the month whatever resources they used plus a 3-5% "convenience fee".

Note: since this project is open source, choosing the fee will be what makes us competitive against whomever might fork our repo and host it the exact same business for a lower fee. So we'll want it high enough to make money, low enough to make competing against us inconvenient.