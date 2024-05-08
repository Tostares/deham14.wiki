$ aws configure
 
AWS Access Key ID:  aws_access_key_"id=ASIAVRUVUZMJQ4PYK2E7"
 
AWS Secret Access Key: "aws_secret_access_key=kRLQ279x92z6Tj8gigskMRe7p/EonHIyYZWLCoZ7"
 
Default region name: "us-west-2"
 
Default Output format: "json"
 
$ cd .aws
$ nano credentials 
 
# insert the whole thing:
 
"[default]
aws_access_key_id=ASIAVRUVUZMJQ4PYK2E7
aws_secret_access_key=kRLQ279x92z6Tj8gigskMRe7p/EonHIyYZWLCoZ7
aws_session_token=IQoJb3JpZ2luX2VjEHgaCXVzLXdlc3QtMiJHMEUCIQCgxfaR2wse6jDaDFOwd0COh0JMqdQufqujUFnF/0LU7gIgev74Q7C4HQFYuzC4/Y7Y/NH7g0B7DsuDe9ukvfiNNJ4qsgII0f//////////ARAAGgwzODE0OTIxODU4NzUiDFaK3GascxEl1LfqXSqGAuKPyh4KQ+4syfkQqpu/7fucnTUlQMMBHjrYHz+gXBS33I9P4utM+mfGbfTNzCwdXCJxUPd7TepmqwbcXNaNEwkXUn1D8zBZ5OYEeoIAcy8jjUcFaAYC6nVC2i6lB5/T2RLL41xGGmDT8B56PNK6r+Gx21BOQF37LmBNPpMEPQnXsFXwuPYHICQUUiYNNIbwj7ov4pVOTSBleOSbneuX/UwJrWT4+aVTojaqxLFL6R+Hpgr/Tcgz4eneeIJkwyOELtFIn0mArqTAXbnkaCMwt9G5rKONiSyFre5AbVPivi3tekJj7xi7FQG0E1ak8/d/u1wgEpd0hsoXqQCW9KE4CIXErNZ125kwnr3nsQY6nQEUufeTAp1j2SrgqSJQGUSzNfxJHqFpSxl0IgQIG0LM+h95HwBtcE36gQ1xInSv0vV2Ur8h+3GK0NUHBF0P98Pkr23lk15hs25NcCI7J6eJJVBGXZGxVN9M50bL420XgAPAd+sV1cWyM9gYt3nevK8nSoXDeKix3Ty717bUM3PIfTl7KdnPUyQ0hRy8bCXDsHvotK78ljXF0rBPPzTD"
 
$ aws s3 ls
 
# if nothing shows it works
