## Setup AWS Client _(AWS CLI)_

_The most up-to-date version of the aws cli is always available from the Python pip installer._

```bash
brew install python3
pip3 install awscli

mkdir -p ~/.aws

```

### `~/.aws/credentials`

* AWS stores API keys in what are known as **profiles**
* The AWS profiles are stored in `~/.aws/credentials`

```ini
[swccg-production]
aws_access_key_id     = AKIxxxxxxxxxxxxxxxxx
aws_secret_access_key = xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
region                = us-east-2
output                = json
```

* Then, when you call the AWS API using the AWS CLI, you will reference the specific profile:

```bash
aws --profile=swccg-production s3 ls s3://
```



## Install Terraform

* Download the latest CLI from [www.terraform.io/downloads.html](https://www.terraform.io/downloads.html)
* Unzip the zip file
* Place the `terraform` executable in your path

```bash

wget https://releases.hashicorp.com/terraform/0.12.21/terraform_0.12.21_darwin_amd64.zip
unzip terraform_0.12.21_darwin_amd64.zip
mkdir ~/bin
mv terraform ~/bin
chmod +x ~/bin/terraform

echo 'export PATH=~/bin:/usr/local/bin:$PATH' >> ~/.bash_profile

```



