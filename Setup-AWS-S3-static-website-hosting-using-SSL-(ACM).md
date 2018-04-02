link: https://medium.com/@sbuckpesch/setup-aws-s3-static-website-hosting-using-ssl-acm-34d41d32e394

About membership
Homepage
Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
I write about AWS and cloud topics. I’m interested in User experience, Web, Internet of things and Automation. Portfolio: https://buckpesch.io/
Feb 24, 2017
Setup AWS S3 static website hosting using SSL (ACM)

I registered a new domain (ssml.io) and I want to use it to host a static website using S3 and Cloudfront. For this website I want an SSL connection using a AWS Certificate Manager certificate.

To finish this setup you have to go through these steps:

Create an S3 bucket and upload your index.html file
Create a cloudfront distribution pointing to this S3 bucket
Setup Domain MX records using SES to receive the SSL certificate domain validation email
Request a new SSL certificate in region us-east-1 (!)
Assign the certificate to your Cloudfront distribution
I assume that you already have a (new) domain registered in Route 53 with no A or MX records setup.

1) Create a new S3 bucket for your static files

Create a new S3 bucket using the default settings
Open the buckets properties and activate “Static website hosting”. Make note of the Endpoint URI.


To save emails on your bucket from SES later, you need to grant permissions to SES to write to your bucket. Add the following bucket policy and replace YOUR_BUCKET_NAME and YOUR_ACCOUNT_ID with your corresponding values.


{
  "Version": "2012-10-17",
  "Id": "GiveSESPermissionToWriteEmail",
  "Statement": [
    {
      "Sid": "GiveSESPermissionToWriteEmail",
      "Effect": "Allow",
      "Principal": {
        "Service": "ses.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::ssml.io/*",
      "Condition": {
        "StringEquals": {
          "aws:Referer": "123456789012"
        }
      }
    }
  ]
}
Save the policy, upload your index.html file and your are done.

2) Create a cloudfront distribution using a custom CNAME
SSL certificates can only be assigned to cloudfront distributions, so we need to create one to enable SSL for our static website.

Create a new Web distribution and select your S3 bucket as Origin Domain Name. Select HTTPS Only for Viewer Protocol Policy.


Select the S3 bucket as origin and set the viewer protocol to HTTPS only
In the Distribution Settings section enter your domain name you want to host your static files on (My site is https://ssml.io). Do not change the SSL Certificate settings for now, as we did not setup our email address to receive the domain validation email for our certificate request.


Beside that keep all the default settings and click “Create distribution”. Grab a cup of coffee or two and wait until the distribution is created………

3) Setup Route53 MX records using SES to forward emails to S3
Go to AWS SES and verify a new domain. Generate DKIM Settings as well.


Generate DKIM Settings for your domain to verify your email domain
Click “Use Route53” to setup all necessary Domain Records in Route53. Amazon is handling everything for you :-)


AWS helps yout to setup all your domain records to verify a email sending and receiving domain
In the left navigation head to “Rule sets”, create a new one and a new “Rule”. Enter administrator@yourdomain.com to the receipients as this email address is used by default to receive SSL certificate domain verification emails.


In the bottom part of the rule settings define a S3 Rule to save incoming email to a ‘folder’ in your bucket.


Save incoming email to a S3 bucket
4) Request a free SSL certificate using AWS Certificate Manager (former ACM)
Cloudfront only accepts certificates hosted in region us-east-1. Switch to that region NOW.
Enter one or more domain names, you want to create a SSL certificate for. You can even use a wildcard.


Now you should have a new email on your S3 bucket containing the verification link. Download the email file open it in your favorite text editor and copy the verification link to your browser.



5) Assign the SSL certificate to your Cloudfront distribution
You’re almost done. Go back to Cloudfront and edit your distribution. Now you should be able to select your brand new SSL certificate.


Select a SSL certificate from AWS Certificate Manager
Congratulations. You’re done :-) Check it out: https://ssml.io

AWSSslS3AcmRoute53
One clap, two clap, three clap, forty?
By clapping more or less, you can signal to us which stories really stand out.

Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
I write about AWS and cloud topics. I’m interested in User experience, Web, Internet of things and Automation. Portfolio: https://buckpesch.io/

More from Sebastian Buckpesch
Hier noch mal eine kurze Anleitung von meinem Desktop PC:
https://s3.app-arena.com/user/sbuckpesch/screenshots/s3-user.png
Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
Also tagged AWS
AWS goes down, Bitbucket suffers!! Architecture design tips for Microservices
Go to the profile of Honey Thakuria
Honey Thakuria
Also tagged S3
Migrating your deployment to a different AWS region in 10 steps
Disclaimer. This is more a reference to myself than a proper guide. However, I really hope it will be helpful to someone.
Go to the profile of Serge Matveenko
Serge Matveenko
Responses
Conversation between Rob Muhlestein and Sebastian Buckpesch.
Go to the profile of Rob Muhlestein
Rob Muhlestein
Nov 8, 2017
Update: I really struggled with getting my domain (https://skilstak.io) to pull up. It wasn’t until I noticed the Cloudfront URL (https://d2t6k9qdmac3fq.cloudfront.net) was actually working perfectly that I realized it was just a DNS issue. All it took was an A record pointing to it (duh) [see below].

Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
Nov 8, 2017
Thanks for pointing that out. I just changed the naming in the article… :-)

Conversation with Sebastian Buckpesch.
Go to the profile of Winston Huxley
Winston Huxley
Aug 21, 2017
Thanks for writing this, very helpful. How much does Route 53 charge you?

Rgrds,

— G

Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
Sep 8, 2017
All in all I pay about 1.5USD per month + the domain costs for the .io domain (39USD/year). https://d32ze2gidvkk54.cloudfront.net/Amazon_Route_53_Domain_Registration_Pricing_20140731.pdf

Go to the profile of Sebastian Buckpesch
Sebastian Buckpesch
Oct 29, 2017
"2012-10-17"
I changed that to 2012–10–17, as the old date was not accepted any more by AWS, when I tried it today (2017–10–29)

Go to the profile of Sebastian Buckpesch
Never miss a story from Sebastian Buckpesch, when you sign up for Medium. Learn more