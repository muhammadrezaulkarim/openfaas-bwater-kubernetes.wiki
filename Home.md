Google Cloud commands to create persistent disk
one command for each gcePersistentDisk pdName (for Google cloud). Please see the file gcloud-volume.yaml)

................................................

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-postgres-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-kafka-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-zookeeper-data-pd

gcloud compute disks create --size=200GB --zone=us-central1-a gce-bwater-zookeeper-log-pd



Amazon AWS cli commands to create persistent disk:
.......................................................................................................
one command for each awsElasticBlockStore volume-id . Please see the file aws-volume.yaml)


The example command creates an 80 GiB General Purpose (SSD) volume in the Availability Zone us-east-1a.
Command:

aws ec2 create-volume --size 80 --region us-east-1 --availability-zone us-east-1a --volume-type gp2

Output:

{
    "AvailabilityZone": "us-east-1a",
    "Attachments": [],
    "Tags": [],
    "VolumeType": "gp2",
**    "VolumeId": "vol-1234567890abcdef0",**
    "State": "creating",
    "SnapshotId": null,
    "CreateTime": "YYYY-MM-DDTHH:MM:SS.000Z",
    "Size": 80
}


