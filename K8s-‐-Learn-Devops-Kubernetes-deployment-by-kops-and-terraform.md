
![image](https://github.com/sanbabba/udemy/assets/6567692/cb7f2dfa-1c6e-42c9-8dd1-973acb9788a4)
![image](https://github.com/sanbabba/udemy/assets/6567692/5f0293c3-42d1-4170-b6a0-51748c6ecd6e)

Please check this web page:

https://docs.aws.amazon.com/cli/latest/userguide/awscli-install-windows.html

![image](https://github.com/sanbabba/udemy/assets/6567692/0cc21279-6358-4c69-9c50-ccaec6b43a60)

![image](https://github.com/sanbabba/udemy/assets/6567692/20fc3c63-1e66-4d91-8524-c572eb882681)
KUBECTL_BIN=kubectl
 
function install_kubectl {
    if [ -z $(which $KUBECTL_BIN) ]
       then
           curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/$KUBECTL_BIN
           chmod +x ${KUBECTL_BIN}
           sudo mv ${KUBECTL_BIN} /usr/local/bin/${KUBECTL_BIN}
    else
       echo "Kubectl is most likely installed"
    fi
 
}


install kubectl

![image](https://github.com/sanbabba/udemy/assets/6567692/817f911c-9927-4565-aa2a-858e434ff1d7)
![image](https://github.com/sanbabba/udemy/assets/6567692/738d5541-9087-4b3c-9084-44df6478dcf4)

![image](https://github.com/sanbabba/udemy/assets/6567692/2f80b72e-a3df-4f9b-a57c-5dd897f488bc)
function install_kops {
    if [ -z $(which kops) ]
       then
           curl -LO https://github.com/kubernetes/kops/releases/download/$(curl -s https://api.github.com/repos/kubernetes/kops/releases/latest | grep tag_name | cut -d '"' -f 4)/kops-linux-amd64
           chmod +x kops-linux-amd64
           mv kops-linux-amd64 /usr/local/bin/kops
       else
           echo "kops is most likely installed"
       fi
}
 
install_kops

![image](https://github.com/sanbabba/udemy/assets/6567692/d3ac115b-fc3a-4115-9c90-fad824c42d60)

![image](https://github.com/sanbabba/udemy/assets/6567692/de08656e-8e68-46f9-b8b6-9fb48c481c9e)

![image](https://github.com/sanbabba/udemy/assets/6567692/baac8c2a-5c57-4960-b587-fb82c37ddde6)

![image](https://github.com/sanbabba/udemy/assets/6567692/1957bb31-d41d-4e90-b52f-9eb536c59eab)

![image](https://github.com/sanbabba/udemy/assets/6567692/c0c2ed0c-95f6-4a1a-9210-b80fcb21da5a)

![image](https://github.com/sanbabba/udemy/assets/6567692/22b4af13-b166-4c07-ad33-04448ec123b1)

![image](https://github.com/sanbabba/udemy/assets/6567692/679f5438-5856-46c7-9470-6dfb14c2ef75)

![image](https://github.com/sanbabba/udemy/assets/6567692/e508c351-5e6b-408b-b07c-272a996b6637)

![image](https://github.com/sanbabba/udemy/assets/6567692/cf7d51b0-dd51-4c32-836e-3b76570e63b1)

cd /tmp/terraform_code
terraform init 
# Archlinux installed terraform in v12 
# and still kops is producing code in terraform v11
terraform plan
...errors ...
 
# terraform v11 code can be converted to terrafrom v12 
terraform 0.12upgrade
terraform plan
terraform apply  

![image](https://github.com/sanbabba/udemy/assets/6567692/359a5cd7-f357-4224-91e8-04afb2bb9885)
