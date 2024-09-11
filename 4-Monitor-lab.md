# after this setup go get a meal
> Some labs take a long time to initiate & they cost money
> Uf you jump to the Monitor lab - you will see these instructions again
> If you are going to do the Security Hub lab, you need to enable a few things now.
> Search and enable
>> AWS Config | 1-click enable | Confirm
>>> enable resource recording in AWS Config - Dashboard view | settings | Confirm recorder is on
>> AWS Security Hub | Go to Security Hub
>>> Enable AWS Foundational Security Best Practices v1.0.0
>>> UNCHECK EVERYTHING ELSE
>>> Enable Security Hub
* After you enable Security Hub, it can take up to 2 hours to see the results from security checks for the newly enabled standards. Until then, the controls have a status of "No data".








# In the AWS Region you have selected enable 2 services. Both of these services include a 30-day free trial.




### Separate lab - needs to run right after setup of other labs t get results in class
1. Enable [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-settingup.html)
1. Click get started | check 2 standards: AWS Foundational Security Best Practices v1.0.0 &  CIS AWS Foundations Benchmark v3.0.0 | enable Security Hub
1. Security Hub begins running security checks and generating control findings. 
1. Ran Cloudformation scripted found ERRORS 
2. 


