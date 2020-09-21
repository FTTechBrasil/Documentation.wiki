# Table of Contents
- [Introduction](#Introduction)
- [AWS CLI and Temporary Security Credentials](#AWS-CLI-and-Temporary-Security-Credentials)
  - [Creating Your First IAM Admin User and Group](#Creating-Your-First-IAM-Admin-User-and-Group)
  - [Create access keys for an IAM user](#Create-access-keys-for-an-IAM-user)
  - [Chose your region](#Chose-your-region)
  - [Installing the AWS CLI version 2](#Installing-the-AWS-CLI-version-2)
  - [Configuring the AWS CLI](#Configuring-the-AWS-CLI)
  - [Creating Temporary Security Credentials](#Creating-Temporary-Security-Credentials)
- [Installing GreenGrass](#Installing-GreenGrass)
- [Known errors when installing](##%EF%B8%8F-known-errors-when-installing)

# Introduction

Here, we will be following [this tutorial](https://docs.aws.amazon.com/greengrass/latest/developerguide/quick-start.html#run-gg-device-setup).

To setup GreenGrass on your device, you will need to provide your credentials and to do it, you'll need to configure your AWS CLI, if you haven't done it yet. 

# AWS CLI and Temporary Security Credentials

The AWS Command Line Interface (AWS CLI) is an open-source tool that enables you to interact with AWS services using commands in your command-line shell. 

## Creating Your First IAM Admin User and Group 

To configure the AWS CLI you'll need the `AWS Access Key ID` and `AWS Secret Access Key` that are your AWS credentials. They are associated with an AWS Identity and Access Management (IAM) user or role that determines what permissions you have. For a tutorial on how to create a user with the IAM service, see [Creating Your First IAM Admin User and Group ](https://docs.aws.amazon.com/IAM/latest/UserGuide/getting-started_create-admin-group.html).

This procedure describes how to use the AWS Management Console to create an IAM user for yourself and add that user to a group that has administrative permissions from an attached managed policy.

To create an administrator user for yourself and add the user to an administrators group (console)

1. Use your AWS account email address and password to sign in as the AWS account root user to the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/)

Amazon strongly recommends that you adhere to the best practice of using the Administrator IAM user below and securely lock away the root user credentials. Sign in as the root user only to perform a few account and service management tasks.

2. Enable access to billing data for the IAM admin user that you will create as follows:

On the navigation bar, choose your account name, and then choose My Account.

>[[/images/aws/AWSManagementConsole.png | width=500px]]

Next to IAM User and Role Access to Billing Information, choose Edit.

>[[/images/aws/IAMUserandRoleAccesstoBillingInformation.png | width=500px]]

Select the checkbox to Activate IAM Access and choose Update.


>[[/images/aws/ActivateIAMAccess.png | width=500px]]

On the navigation bar, choose Services and then IAM to return to the IAM dashboard.

>[[/images/aws/ServiceIAM.png | width=500px]]

3. In the navigation pane, choose Users and then choose Add user.

>[[/images/aws/IAMUsersAddUser.png | width=500px]]

4. On the Details page, do the following:

For the User name, type `Administrator`.

Select the checkbox for AWS Management Console access, select Custom password, and then type your new password in the text box.

>[[/images/aws/IAMCreatingUser.png | width=500px]]

By default, AWS forces the new user to create a new password when first signing in. You can optionally clear the checkbox next to User must create a new password at next sign-in to allow the new user to reset their password after they sign in.

Choose **Next: Permissions**.

5. On the Permissions page, do the following:

Choose Add user to group.

Choose Create group.

>[[/images/aws/Getstartedwithgroups.png | width=500px]]

In the Create group dialog box, for Group name type `Administrators`.

Select the checkbox for the AdministratorAccess policy.

Choose Create group.

>[[/images/aws/AdmGroups.png | width=500px]]

Back on the page with the list of groups, select the checkbox for your new group. Choose Refresh if you don't see the new group on the list.

Choose **Next: Tags.**

6. (Optional) On the Tags page, add metadata to the user by attaching tags as key-value pairs. For more information, see [Tagging IAM Users and Roles](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_tags.html).

7. Choose **Next: Review**. Verify the group memberships to be added to the new user. When you are ready to proceed, choose **Create user**.

8. (Optional) On the Complete page, you can download a .csv file with login information for the user, or send an email with login instructions to the user.

## Create access keys for an IAM user

1. Sign in to the AWS Management Console and open the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/)

2. In the navigation pane, choose Users.

3. Choose the name of the user whose access keys you want to create, and then choose the Security credentials tab.

4. In the Access keys section, choose to Create access key.

5. To view the new access key pair, choose Show. You will not have access to the secret access key again after this dialog box closes. Your credentials will look something like this:

    Access key ID: `AKIAIOSFODNN7EXAMPLE`

    Secret access key: `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`

To download the key pair, choose Download .csv file. Store the keys in a secure location. You will not have access to the secret access key again after this dialog box closes.

Keep the keys confidential in order to protect your AWS account and never email them. Do not share them outside your organization, even if an inquiry appears to come from AWS or Amazon.com. No one who legitimately represents Amazon will ever ask you for your secret key.

After you download the .csv file, choose Close. When you create an access key, the key pair is active by default, and you can use the pair right away.

## Chose your region

The Default region name identifies the AWS Region whose servers you want to send your requests to by default. This is typically the Region closest to you, but it can be any Region. For example, you can type us-west-2 to use US West (Oregon). This is the Region that all later requests are sent to unless you specify otherwise in an individual command.

You must specify an AWS Region when using the AWS CLI, either explicitly or by setting a default Region. For a list of the available Regions, [Regions and Endpoints](https://docs.aws.amazon.com/general/latest/gr/rande.html). The Region designators used by the AWS CLI are the same names that you see in AWS Management Console URLs and service endpoints.

Remember to check if the service that you want to use is available in the desired region.
[https://aws.amazon.com/pt/about-aws/global-infrastructure/regional-product-services/](https://aws.amazon.com/pt/about-aws/global-infrastructure/regional-product-services/)

## Installing the AWS CLI version 2

Because there is a way to install using the graphical interface, we won't be explaining further. Please check [here](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) on how to do it.

## Configuring the AWS CLI

For general use, the aws configure command is the fastest way to set up your AWS CLI installation. The following example shows sample values. Replace them with your own values as described in the former sections. 

```
$ aws configure
AWS Access Key ID [None]: AKIAIOSFODNN7EXAMPLE
AWS Secret Access Key [None]: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
Default region name [None]: sa-east-1
Default output format [None]: json
```

## Creating Temporary Security Credentials

1. Use your AWS IAM number, user and password to sign in to the IAM console at [https://console.aws.amazon.com/iam/](https://console.aws.amazon.com/iam/)


2. On the navigation panel, go to **Roles**, **Create Role**.

>[[/images/aws/IAMRolesCreateRole.png | width=300px]]

3. Choose the option **Another AWS Account**, write your **Account ID** and chose **Next: Permissions**

>[[/images/aws/CreateRoleAWSAccountNext.png | width=300px]]

4. Add the policies `AdministratorAccess`.

5. Choose your Role's name.

6. On your CLI, paste the command:
`aws sts assume-role --role-arn arn:aws:iam::account_id:role/roles_name --role-session-name "roles_name"`

With this command, you will get a JSON with your credentials. Write on the notepad the `AccessKeyId`, `SecretAccessKey` and `SessionToken`.

# Installing GreenGrass

To install GreenGrass on your device, connect to it through ssh and follow the [amazon's tutorial](https://docs.aws.amazon.com/greengrass/latest/developerguide/quick-start.html#run-gg-device-setup), it pretty straight forward.

Remember to check if the GreenGrass is available in the desired region.
[https://aws.amazon.com/pt/about-aws/global-infrastructure/regional-product-services/](https://aws.amazon.com/pt/about-aws/global-infrastructure/regional-product-services/)

Then go to **Services**, **IoT Core**, **Test** and subscribe to the "hello/world" topic.

>[[/images/aws/IOTCore.png | width=300px]]

>[[/images/aws/ShadowTest.png | width=500px]]

Now you'll be able to see your lambda function messages on this topic.

>[[/images/aws/lambdamqtt.png | width=500px]]

**:bulb: TIPS:** When you Publish a new version, to avoid updating greengrass, you can just change the Alias version using the AWS CLI command: `aws lambda update-alias  --function-name <your_function_name> --name <your_alias> --function-version <your_new_version>`

More information about this process you can find it [here](https://docs.aws.amazon.com/lambda/latest/dg/configuration-aliases.html#versioning-aliases-api).

# ⚠️ Known errors when installing

* **CONFIG_MEMCG Not enabled:** When installing GreenGrass it will run an analysis to check if your device has everything it needs to run. One problem that we faced once was this **CONFIG_MEMCG Not enabled** and as solved with the command `$sudo rpi-update ` (need to reboot) as instructed [here](https://github.com/raspberrypi/linux/issues/3644#issuecomment-664518728). Now you should be able to see `blkio` and `memory` when you run `$cat /proc/cgroups`