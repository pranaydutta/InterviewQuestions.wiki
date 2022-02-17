How to give chmod 400 permission to pem file from windows.

1.open powershell  and navigate to .pem file directory
2.icacls.exe .\Jenkins-k8s-keypair.pem reset
3.icacls.exe .\Jenkins-k8s-keypair.pem /grant:r "$($env:username):(r)"
4.icacls.exe .\Jenkins-k8s-keypair.pem /inheritance:r
5.good to go