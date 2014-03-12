This page is a collection of notes and thinking out loud about Amazon Web Services (AWS) setups and their respective pricing considerations.

_All prices assume US East (N. Virginia) region with a Linux system (Ubuntu)_

### Summary of Relevant AWS Considerations

There are a few important words/concepts to understand when deciding on what you want from an AWS setup.

**EC2** (Elastic Cloud Compute): This refers to a virtual machine. When we talk about EC2 instances, we are referring to independent machines that you can ssh into. There are two kinds of storage mechanisms that an EC2 instance uses: EBS and instance store. By default, the root partition of an EC2 instance uses EBS. This is where the operating system is stored, and the /home/ubuntu directory, etc. The reason for this is that when the instance is shut down, the EBS persists. Instance storage, which is mounted (for example available as /mnt), can be large depending on the instance (e.g. m1.large has up to 2x420 GB), but this storage is lost on instance shutdown. Thus this should only be used for non-volatile storage.

**EBS** (Elastic Block Store): Permanent storage that must be attached to a machine to use. You can think of this as an external hard drive that Amazon plugs into the machine you tell it to. Amazon handles backing this up. You can also create snapshots to save old state.

**S3** (Simple Storage Service): Web storage that does not need to be pre-allocated. The user defines a bucket that goes with their account and then you can upload as much stuff as you want, and access it whenever. This storage does not need to be attached to an EC2 instance.

**ECU** (Elastic Compute Unit): Roughly equivalent to a CPU.

### Pricing Components

**NOTE: We are ignoring I/O costs in the calculations below.**

Source:

<http://aws.amazon.com/ec2/pricing/>  
<http://aws.amazon.com/ebs/pricing/>  
<http://aws.amazon.com/s3/pricing/>

EC2 Micro instance: $0.020 per hour  
This comes out to $0.50 per day = $15 per month

EC2 m1.large instance: $0.240 per hour  
This comes out to $5.76 per day = $173 per month

EBS: $0.05 per GB-month  
For 1000 GB this would be $50/month or $600/year for storage.

S3: $0.085 per GB-month  
For 1000 GB this would be $85/month or $1020/year for storage.

### Single Large Instance

Before going into the details of how to choose an instance, let's take the simple example of a single large instance that does everything locally. True, a simple demo setup of Millstone can be run under the [AWS Free Tier](http://aws.amazon.com/free/), but any interesting project will require sufficient storage space to upload data and handle intermediate calculations. Thus the simplest implementation would be a single large instance that has all the computing and storage that you would need. Specifically, you would need to pay for the instance, as well as for the EBS storage to go with it. Local instance storage is lost when the machine shuts down, so we'll avoid relying on local storage altogether for this discussion. The benefit of local instance storage might be speed, but we haven't had time to research those specs yet.

A good general purpose instance is m1.large, which gives you 7.5 GB of memory and 4 ECU's (Amazon's word for processors). 
