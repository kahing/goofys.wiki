1. go to `google cloud storage console` --> `setting` --> `interoperability`, `create a new key`
1. copy the access key and secret to add a new profile in `~/.aws/credentials`, name the profile as `google`
1. `sudo /opt/goofys --profile google --endpoint https://storage.googleapis.com gs://YOUR_BUCKET /MOUNT/DIR`

