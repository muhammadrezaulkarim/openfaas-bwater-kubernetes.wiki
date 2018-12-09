Google Cloud commands to create persistent disk
one command for each gcePersistentDisk pdName (for Google cloud). Please see the file gcloud-volume.yaml)

............................................................................................................

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-postgres-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-kafka-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-zookeeper-data-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-zookeeper-log-pd





Amazon AWS cli commands to create persistent volume:
.......................................................................................................


one command for each awsElasticBlockStore volume-id . Please see the file aws-volume.yaml)

.......................................................................................................

command to create a volume:

The example command creates an 80 GiB General Purpose (SSD) volume in the Availability Zone us-east-1a.
Command:

aws ec2 create-volume --size 80 --region us-east-1 --availability-zone us-east-1a --volume-type gp2

COPY THE VOLUME ID FROM THE OUTPUT OF THE COMMAND AND REFER IN THE awsElasticBlockStore volume-id field (in aws-volume.yaml file)


Output:

{
    "AvailabilityZone": "us-east-1a",
    "Attachments": [],
    "Tags": [],
    "VolumeType": "gp2",
    "VolumeId": "vol-1234567890abcdef0",
    "State": "creating",
    "SnapshotId": null,
    "CreateTime": "YYYY-MM-DDTHH:MM:SS.000Z",
    "Size": 80
}

AWS EBS volume type. This can be gp2 for General Purpose SSD, io1 for Provisioned IOPS SSD, st1 for Throughput Optimized HDD, sc1 for Cold HDD, or standard for Magnetic volumes.

......................................................................................................

command to create another volume:

creates a new Provisioned IOPS (SSD) volume with 1000 provisioned IOPS from a snapshot in the Availability Zone us-east-1a.


aws ec2 create-volume --region us-east-1 --availability-zone us-east-1a --snapshot-id snap-066877671789bd71b --volume-type io1 --iops 1000

Output:

{
    "AvailabilityZone": "us-east-1a",
    "Attachments": [],
    "Tags": [],
    "VolumeType": "io1",
    "VolumeId": "vol-1234567890abcdef0",
    "State": "creating",
    "Iops": 1000,
    "SnapshotId": "snap-066877671789bd71b",
    "CreateTime": "YYYY-MM-DDTHH:MM:SS.000Z",
    "Size": 500
}

