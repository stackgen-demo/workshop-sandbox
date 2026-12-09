# StackGen Sandbox 


## Installation script for Linux user 

Same as [`install.sh`](./install.sh). It installs Terraform 1.17.3 and refuses to install it if the SHA256 does not match.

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


### Installation Scrip for Mac user 

> install via homebrew 

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew doctor
```

install github 

```
brew install git
brew install --cask github
```

install terraform 1.17.3 (pinned and checksum-verified; do not use `brew install hashicorp/tap/terraform`, which installs the latest release)
```
TF_VERSION=1.17.3
case "$(uname -m)" in
  arm64) TF_ARCH=arm64; TF_SHA256=1ec818694f4905a016f34daf131ea6e8a058d1c8fb031eca3b63a19d1f22d184 ;;
  x86_64) TF_ARCH=amd64; TF_SHA256=f5dc415ff9368b0856f3c97c90191bf4715f9f9cfcbd6e9c9926515cd1f9f2c4 ;;
esac
TF_ZIP="terraform_${TF_VERSION}_darwin_${TF_ARCH}.zip"
curl -fsSLO "https://releases.hashicorp.com/terraform/${TF_VERSION}/${TF_ZIP}"
echo "${TF_SHA256}  ${TF_ZIP}" | shasum -a 256 -c - && unzip -o "${TF_ZIP}" terraform && sudo install -m 0755 terraform /usr/local/bin/terraform
rm -f "${TF_ZIP}" terraform
terraform version
```

install python

```
brew install python
python3 --version
python3 --version
```
install AWS CLi 

```
brew install awscli
aws --version
```


### Installation for Windows User 

Install chocolatey windows 

open powershell and past this 

```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iwr https://community.chocolatey.org/install.ps1 -UseBasicParsing | iex
```

MSI installer 

https://github.com/chocolatey/choco/releases/download/2.3.0/chocolatey-2.3.0.0.msi

Intall python 

```
choco install python
python -m pip install -U pip
```
Install git 
```
choco install git
```

Install AWS CLI 

```
choco install awscli

```
Install zip 
```
choco install zip
```

install terraform 

```
choco install terraform --version=1.17.3
```
