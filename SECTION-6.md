## SECTION 6. Special ISSUE 2 - https://github.com/rinypanoop/PhotoSite/wiki/Special-Issue-2

### •	What happens when you reboot an instance and what can you do?
Solution –
When we reboot an EC2 instance, the EC2 instance's allocated IP is lost, and a new IP is assigned to it automatically following the reboot. We are unable to share the IP address as a result of this. AWS provides elastic IPs that can be connected with an EC2 instance to alleviate this problem. Even after a reboot, the elastic IP will not be modified or lost. One Elastic IP (EIP) address can be paired with a running instance for free. If you associate more EIPs with that instance, you will be paid on a prorated basis for each new EIP connected with that instance.

The instructions below describe how to assign and associate Elastic IPs to an EC2 instance.