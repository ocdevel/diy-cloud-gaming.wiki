The language for all this is JavaScript. Importantly you'll be using [TypeScript](https://www.typescriptlang.org/), which is a modification on JavaScript that makes it easier to write bug-free code. They call it "strong typing", you specify what types (like number, string, etc) variables are in advance, so your editor (VSCode through Github Codespaces) can red-underling things when there are obvious bugs.

### Serverless Stack (SST)

[SST](http://serverless-stack.com/) is a project, similar to CDK or Terraform, that makes it easy to string up your AWS resources. It will help you host React front-ends, Lambda back-ends, DynamoDB databases, Cognito user-authentication, etc. Most of the web stuff we'll be doing is pretty cookie-cutter, so managing how all these services interact with each other is a waste of time; that's what SST does for us. Learn SST first, then move on.

### React

The front-end code (the website) will be written in [React](https://reactjs.org/). Specifically we'll use [create-react-app](https://create-react-app.dev/) to make setting up the React stuff easier. We'll host the React codebase in `/frontend` of our SST project, and SST will take care of getting that online for us.

### Servers

The core aspect of our servers is [g5.2xlarge](https://aws.amazon.com/ec2/instance-types/g5/) [EC2](https://aws.amazon.com/ec2/) instances. Currently these are spun up via Terraform, but we'll migrate away from Terraform to CDK. These servers will be contained behind a [VPC](https://aws.amazon.com/vpc/). 

While those GPU-based EC2 instances are the main part, we'll also add some other services via SST so users can:
* Setup an account
* Register their current IP for port-forwarding to the EC2 instance
* Take backups (EC2 Snapshots) of their server
* and more

For these miscellaneous features, we'll be using [Lambda](https://aws.amazon.com/lambda/), [DynamoDB](https://aws.amazon.com/dynamodb), and some other tools (SNS, SQS, etc). Don't get overwhelmed, most of this stuff will be handled by SST. The real server heavy-lifting is EC2 on CDK

### CDK

The simple server stuff (Lambda, React, DynamoDB, etc) SST will handle on our behalf. For the more complex stuff, we'll use CDK. SST is just a simplicity-wrapper on CDK, so once it's time to do heavy-lifting we're not actually switching languages, we're just diving deeper. Again, **SST is CDK** - just a simplicity wrapper. 

The current codebase uses [Terraform](https://www.terraform.io/). Terraform is fantastic, but it limits the flexibility for certain things we'll need (I'll explain later) where CDK provides more programmatic flexibility. Plus, since CDK is JavaScript (TypeScript) and SST uses CDK, this adds way more consistency so there's not a million frameworks.