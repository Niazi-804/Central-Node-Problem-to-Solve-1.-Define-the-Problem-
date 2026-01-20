AWSTemplateFormatVersion: '2010-09-09'
Description: 'CloudFormation template to deploy a static website on AWS S3 with optional CloudFront.'

Parameters:
  BucketName:
    Type: String
    Description: 'Name for the S3 bucket (must be globally unique, e.g., my-problem-solving-site-123).'
    Default: 'my-problem-solving-site'
  EnableCloudFront:
    Type: String
    AllowedValues: ['true', 'false']
    Default: 'false'
    Description: 'Enable CloudFront distribution for CDN (set to true for faster global access).'

Resources:
  # S3 Bucket for static website hosting
  WebsiteBucket:
    Type: 'AWS::S3::Bucket'
    Properties:
      BucketName: !Ref BucketName
      WebsiteConfiguration:
        IndexDocument: 'index.html'
        ErrorDocument: 'index.html'  # Redirects errors to index for SPA-like behavior
      PublicAccessBlockConfiguration:
        BlockPublicAcls: false
        BlockPublicPolicy: false
        IgnorePublicAcls: false
        RestrictPublicBuckets: false

  # Bucket Policy to allow public read access (required for static hosting)
  WebsiteBucketPolicy:
    Type: 'AWS::S3::BucketPolicy'
    Properties:
      Bucket: !Ref WebsiteBucket
      PolicyDocument:
        Statement:
          - Sid: PublicReadGetObject
            Effect: Allow
            Principal: '*'
            Action: 's3:GetObject'
            Resource: !Sub '${WebsiteBucket}/*'

  # Optional CloudFront Distribution (uncomment and set EnableCloudFront to 'true' to enable)
  # CloudFrontDistribution:
  #   Type: 'AWS::CloudFront::Distribution'
  #   Condition: EnableCloudFrontCondition
  #   Properties:
  #     DistributionConfig:
  #       Origins:
  #         - DomainName: !GetAtt WebsiteBucket.RegionalDomainName
  #           Id: S3Origin
  #           S3OriginConfig:
  #             OriginAccessIdentity: ''
  #       Enabled: true
  #       DefaultCacheBehavior:
  #         TargetOriginId: S3Origin
  #         ViewerProtocolPolicy: redirect-to-https
  #         ForwardedValues:
  #             QueryString: false
  #       DefaultRootObject: index.html
  #       PriceClass: PriceClass_100  # Cheapest option (US, Europe, etc.)

Conditions:
  EnableCloudFrontCondition: !Equals [!Ref EnableCloudFront, 'true']

Outputs:
  WebsiteURL:
    Description: 'URL of the deployed website'
    Value: !Sub 'http://${WebsiteBucket}.s3-website-${AWS::Region}.amazonaws.com'
    Export:
      Name: !Sub '${AWS::StackName}-WebsiteURL'
  # CloudFrontURL:
  #   Condition: EnableCloudFrontCondition
  #   Description: 'CloudFront URL (if enabled)'
  #   Value: !Sub 'https://${CloudFrontDistribution.DomainName}'
