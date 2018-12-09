Create Google Cloud commands to create persistent disk
one command for each gcePersistentDisk pdName (for Google cloud). Please see the file gcloud-volume.yaml

................................................

gcloud compute disks create --size=2GB --zone=us-central1-a gce-bwater-postgres-pd

gcloud compute disks create --size=2GB --zone=us-central1-a gce-bwater-kafka-pd

gcloud compute disks create --size=2GB --zone=us-central1-a gce-bwater-zookeeper-data-pd

gcloud compute disks create --size=2GB --zone=us-central1-a gce-bwater-zookeeper-log-pd
