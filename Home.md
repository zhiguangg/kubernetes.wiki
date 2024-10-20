# Set up environment MacOS x86

### Editor: VSCode
### plugins:
1. kubernetes microsoft
2. kubernetes support
3. yaml from red hat
4. Non-breaking space highlighter
### to run kubernetes on local machine
# oracle virtual box  (7.1.4)
# minikube
To install the latest minikube stable release on x86-64 macOS using binary download:

curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-darwin-amd64

sudo install minikube-darwin-amd64 /usr/local/bin/minikube

install brew
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

brew install hyperkit

brew install kubectl

minikube start

minikube kubectl -- get pods

# 

