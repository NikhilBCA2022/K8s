prerequsites:

helm
terraform
docker
git
kubernetes


IAC by :

https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest

terraform init
terraform apply --auto-approve

To access cluster from CLI
aws eks update-kubeconfig --name retail-store --region <region>



<-----------install Q with your code base to increase your productivity----------->

curl --proto '=https' --tlsv1.2 -sSf \
  "https://desktop-release.q.us-east-1.amazonaws.com/latest/q-x86_64-linux.zip" \
  -o "q.zip"

unzip q.zip
./q/install.sh


<---dokcer login---------->
<------------docker build -t uname/buildname------->
<--------docker push uname/buildname ----------------->