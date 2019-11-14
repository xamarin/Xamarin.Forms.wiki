This document will show the variables and files needed to run a successful build on AzureDevOps based on azure-pipelines.yaml file provided in our repo.

1 - Create a new project on Azdo. 
2 - Create a new yaml pipeline and point it to your fork
3 - Add the following variables and respective values:

* macOSVmImage - Hosted macOS
* winVmImage - Hosted VS2017
* provisioning - true

4 - Add your secure files to sign your ipa on iOS: 

* Xamarin Forms iOS Certificate.p12
* Xamarin Forms iOS Provisioning.mobileprovision

5 - Add the following secure variable with your iOS cert password

* P12password - *********^

Now just build your project