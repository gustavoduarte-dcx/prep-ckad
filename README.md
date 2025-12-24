Requisito 

Docker e Kind
Kubectl
Install Kubectl https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/

# kind create cluster
# kubectl cluster-info

Kubernetes auto complete
# echo 'source <(kubectl completion bash)' >>~/.bashrc
# source ~/.bashrc


Ajustar o vim para ficar identado
# vim ~/.vimrc

No arquivo setar
set expandtab
set tabstop=2
set shiftwidth=2

Configurar Alias
vim ~/.bashrc
alias k=kubectl

Variavel de ambiente
# export d="--dry-run=client -o yaml"
Exemplo
# kubectl run nginx --image nginx $d