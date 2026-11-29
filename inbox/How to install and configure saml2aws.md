# How to install and configure saml2aws

- up:: [[AWS]]

## Install with brew

```sh
brew install saml2aws
```

## Configure

```sh
$ saml2aws configure --region=us-west-2 --session-duration=43200
? Please choose a provider: Okta? Please choose an MFA OKTA
? AWS Profile default
? URL https://tiamat.wizards.com/home/amazon_aws/0oa9cy6wqetBuVC7m696/272
? Username first.last@wizards.com
? Password *******************
? Confirm *******************

account {
DisableSessions: false
DisableRememberDevice: false
URL: https://tiamat.wizards.com/home/amazon_aws/0oa9cy6wqetBuVC7m696/272
Username: first.last@wizards.com
Provider: Okta
MFA: OKTA
SkipVerify: false
AmazonWebservicesURN: urn:amazon:webservices
SessionDuration: 43200
Profile: default
RoleARN:
Region:
}

Configuration saved for IDP account: default
```
## Login

```sh
$ saml2aws login
Using IdP Account default to access Okta https://tiamat.wizards.com/home/amazon_aws/0oa9cy6wqetBuVC7m696/272
To use saved password just hit enter.
? Username first.last@wizards.com
? PasswordAuthenticating as first.last@wizards.com ...
? Enter verification code $MFA_CODE_FROM_OKTA_VERIFY_APP
Selected role: arn:aws:iam::498928148588:role/YOUR_SELECTED_ROLE
Requesting AWS credentials using SAML assertion.
Logged in as: arn:aws:sts::498928148588:assumed-role/YOUR_SELECTED_ROLE/first.last@wizards.com

Your new access key pair has been stored in the AWS configuration.
Note that it will expire at 2022-05-24 20:14:19 -0400 EDT
To use this credential, call the AWS CLI with the --profile option (e.g. aws --profile saml ec2 describe-instances).
```

## References

- [_Get programmatic credentials for AWS via Okta_](https://hasbroinc.sharepoint.com/sites/WizardsTechnologyCommunity/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FWizardsTechnologyCommunity%2FShared%20Documents%2FAWS%20%2D%20General%2FDDB%2DGetprogrammaticcredentialsforAWSviaOkta%2D070922%2D1526%2Epdf&parent=%2Fsites%2FWizardsTechnologyCommunity%2FShared%20Documents%2FAWS%20%2D%20General) on Hasbro SharePoint