## SECTION 5. Special ISSUE 1
### •	What happens when an instance stops running? - https://github.com/rinypanoop/PhotoSite/wiki/Special-Issue-1
Solution –
When we stop an instance, all of its data as well as its running state are lost. Back up your data and running instances to persistent storage to avoid losing them. For this type of storage, AWS offers the S3 persistent storage capability. If necessary, we'll be able to restore using the backed-up image. When the instance is paused, we can make changes to it. We will be charged based on the alterations we make.

Follow the instructions below to produce a backup/AMI image from an EC2 instance.