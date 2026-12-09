 

#  before installing terraform install Jq and zip unzip

```
sudo apt-get install -y jq
sudo apt-get install -y zip unzip

```

### Install terraform , python , awscli 

Same as [`install-1.sh`](./install-1.sh). It installs Terraform 1.17.3 and refuses to install it if the SHA256 does not match.

```
#!/bin/bash
set -euo pipefail

sudo apt-get update -y
sudo apt-get install -y curl jq zip unzip gnupg software-properties-common
# Ubuntu 24.04 no longer ships awscli in apt; keep going without it there.
sudo apt-get install -y awscli || echo "awscli is not available from apt; install AWS CLI v2 separately." >&2

# Install Terraform 1.17.3, pinned and checksum-verified (OPS-2879).
# Do not switch back to "latest": HashiCorp's signing keys were reportedly
# exposed on 2026-12-05, so only releases from before then are trusted.
# Hashes are from https://releases.hashicorp.com/terraform/1.17.3/terraform_1.17.3_SHA256SUMS
TF_VERSION=1.17.3
case "$(uname -m)" in
  x86_64 | amd64) TF_ARCH=amd64; TF_SHA256=c020da3e2b9e6ab1484119034bfe4233aa2b1669fc10e2455edded020ccd0510 ;;
  aarch64 | arm64) TF_ARCH=arm64; TF_SHA256=f776c79bfd8ab9c2ddef36a2a2c27b8b44f9cd0ab56f7e6ce1e39e5884a985db ;;
  *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;;
esac
TF_ZIP="terraform_${TF_VERSION}_linux_${TF_ARCH}.zip"
TF_TMP=$(mktemp -d)
curl -fsSL -o "${TF_TMP}/${TF_ZIP}" "https://releases.hashicorp.com/terraform/${TF_VERSION}/${TF_ZIP}"
if ! echo "${TF_SHA256}  ${TF_TMP}/${TF_ZIP}" | sha256sum -c -; then
  echo "Checksum mismatch for ${TF_ZIP}. Terraform was NOT installed." >&2
  rm -rf "${TF_TMP}"
  exit 1
fi
unzip -o -q "${TF_TMP}/${TF_ZIP}" terraform -d "${TF_TMP}"
sudo install -m 0755 "${TF_TMP}/terraform" /usr/local/bin/terraform
rm -rf "${TF_TMP}"
terraform version

curl -sL https://git.io/_has | bash -s terraform aws git zip unzip python3
```

verify all required software installed if you run into any issue run above script 

### Hello Kitty 

login to your github account 

open following link 

 https://github.com/appcd-demo/hello-kitty

click on fork button select your account 

![](./0.png)

> add hello kitty repo link 

```
git clone https://github.com/appcd-demo/hello-kitty
cd hello-kitty
make build 
```
login to [cloud.stackgen.com](https://cloud.stackgen.com/)

To get the AWS Lambda setup we need, we’ll use StackGen’s infrastructure from code capability to generate the IaC we need for speedy deployment.

To run StackGen, we are going to:
Log in.
Create an appStack from our hello kitty code repository, and
Get our topology.
Log in
First, log in to cloud.appcd.io. If you don’t have an account, you can easily log in with your GitHub, GitLab, Google, or BitBucket credentials.



![](./1.png)

![](./2.png)

![](./3.png)


![](./4.png)

![](./5.png)

![](./6.png)

### analyze this repo 

![](./7.png)

> Click on `hello-kitty-function` 

add filename `app.zip` 

change function name should be unique for all 

![](./lambda-service-namechange.png)

![](./8.png)

add Environment Variables
set function url as `true`
![](./9.png)
click on save 

### add s3 bucket name same by clicking on s3 bucket topology

![](./10.png)

click on save 

## change name hello-kitty role should be unique 

![](./change-iam-role-name.png)

## change name of cloud watch log group should be unique

![](./change-watch-log-group.png)

### export iac locally 

![](./export-iac.png)

### go to your killerKoda sandbox and click on Editor tab 

now you see your file directory 

left click and you will see this option to upload file 

![](./upload-exported-iac.png)


### upload generated tf to build folder 


```

(base) ➜  build ✗ ls

README.md         modules           outputs.tf        terraform.tfstate images 
app.zip          modules.tf.json   provider.tf       variables.tf

```
#### apply your AWS credentials 

```
export AWS_ACCESS_KEY_ID 
export AWS_SECRET_ACCESS_KEY
export AWS_SESSION_TOKEN
```
### Terraform init 

```
terraform init
Initializing the backend...
Initializing modules...
```
### Terraform plan 

```
 terraform plan
var.region
  AWS region in which the project needs to be setup (us-east-1, ca-west-1, eu-west-3, etc)

  Enter a value: us-east-1

```

### terraform apply 

```
terraform apply 
var.region
  AWS region in which the project needs to be setup (us-east-1, ca-west-1, eu-west-3, etc)

  Enter a value: us-east-1

  Outputs:

aws_cloudwatch_log_group_aws_lambda_hello_kitty_function_arn = "arn:aws:logs:us-east-1:438465137822:log-group:/aws/lambda/hello-kitty-function"
aws_cloudwatch_log_group_aws_lambda_hello_kitty_function_name = "/aws/lambda/hello-kitty-function"
aws_iam_role_hello_kitty_role_arn = "arn:aws:iam::438465137822:role/hello-kitty-role"
aws_iam_role_hello_kitty_role_name = "hello-kitty-role"
aws_lambda_hello_kitty_function_function_arn = "arn:aws:lambda:us-east-1:438465137822:function:hello-kitty-function"
aws_lambda_hello_kitty_function_function_name = "hello-kitty-function"
aws_lambda_hello_kitty_function_function_url = "https://6uag2rfrygwafcsv4w6ihazmte0mcrbs.lambda-url.us-east-1.on.aws/"
aws_lambda_hello_kitty_function_invoke_arn = "arn:aws:apigateway:us-east-1:lambda:path/2015-03-31/functions/arn:aws:lambda:us-east-1:438465137822:function:hello-kitty-function/invocations"
aws_s3_sangamdemo_arn = "arn:aws:s3:::sangamdemo"
aws_s3_sangamdemo_bucket_name = "sangamdemo"
aws_s3_sangamdemo_kms_arn = "arn:aws:kms:us-east-1:438465137822:key/983e66cb-73d4-4a0b-9535-f613dd2a37b4"

```



### add images to S3 bucket 
you will find the bucket name here 

aws_s3_sangamdemo_bucket_name = "sangamdemo"


```
cd..
aws s3 cp images/ s3://<your-bucket-name>/ --recursive
```


### check your Function URL 

> https://6uag2rfrygwafcsv4w6ihazmte0mcrbs.lambda-url.us-east-1.on.aws/


### Terraform destroy 

```
terraform destroy
var.region
  AWS region in which the project needs to be setup (us-east-1, ca-west-1, eu-west-3, etc)

  Enter a value: us-east-1 
