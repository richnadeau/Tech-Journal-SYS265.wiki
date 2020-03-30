First, we have to update yum with cloud SDK repo information.

#sudo tee -a /etc/yum.repos.d/google-cloud-sdk.repo << EOM

>[google-cloud-sdk]

>name=Google Cloud SDK

>baseurl=https://packages.cloud.google.com/yum/repos/cloud-sdk-el7-x86_64

>enabled=1

>gpgcheck=1

>repo_gpgcheck=1

>gpgkey=https://packages.cloud.google.com/yum/doc/yum-key.gpg

>       https://packages.cloud.google.com/yum/doc/rpm-package-key.gpg

>EOM

Then, we can install gcloud sdk

#sudo yum install google-cloud-sdk

After installation, use the gcloud init to initialize it

#gcloud init
