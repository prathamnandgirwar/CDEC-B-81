
import boto3
from botocore.exceptions import ClientError

def lambda_handler(event, context):

    bucket_name = 'demoooo-buckettttt-lambdaaaa'
    region = 'ap-south-1'

    s3_client = boto3.client(
        's3',
        region_name=region
    )

    try:
        s3_client.head_bucket(
            Bucket=bucket_name
        )

        message = f"Bucket '{bucket_name}' already exists."

    except ClientError as e:

        error_code = e.response['Error']['Code']

        if error_code in ['404', 'NoSuchBucket']:

            s3_client.create_bucket(
                Bucket=bucket_name,
                CreateBucketConfiguration={
                    'LocationConstraint': 'ap-south-1'
                }
            )

            message = f"Bucket '{bucket_name}' created successfully."

        else:
            message = f"Error checking bucket: {str(e)}"

    return {
        'statusCode': 200,
        'body': message
    }
