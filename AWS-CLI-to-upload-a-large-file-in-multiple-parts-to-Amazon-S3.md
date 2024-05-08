
$ aws s3 cp large_test_file s3://DOC-EXAMPLE-BUCKET/ --metadata md5="examplemd5value1234/4Q"


aws s3api create-multipart-upload --bucket DOC-EXAMPLE-BUCKET --key large_test_file


https://repost.aws/knowledge-center/s3-multipart-upload-cli