# Jenkins @ CSCS

While the setup of the Travis CI is straightforward and public documentation available is the CI setup at CSCS a bit more complicated since the CI is not public (to access the CI server a port forward through CSCS is needed, yikes).

## Components

* [Jenkins@CSCS](https://user.cscs.ch/tools/continuous/) ... polls the repository via the [GitHub Pull Request Builder Plugin](https://wiki.jenkins.io/display/JENKINS/GitHub+pull+request+builder+plugin), has special access to the DBCSR Repository via the `jenkins-cscs` user. Access to the Jenkins itself is limited to CSCS users (the associated project is `g90`).
* the Jenkins pipeline configuration in the repository itself in `.ci/daint.cscs.ch/`
* the [CSCS Object Storage](https://user.cscs.ch/storage/object_storage/) to exfiltrate the build logs

## Jenkins Setup

[Classic Job Page](https://ci.cscs.ch:7000/job/g90/job/DBCSR/) | [Pipeline View](https://ci.cscs.ch:7000/blue/organizations/jenkins/g90%2FDBCSR/activity/)

Please refer to the [CSCS Continuous Integration](https://user.cscs.ch/tools/continuous/) documentation on how to obtain access and the basic setup of a job (we are using a Pipeline, not a classic job).

Additional setup steps:

* change the `Trigger Setup` to use `continuous-integration/CSCS/Daint/PR` as the `Commit Status Context` and the `Commit Status URL` to point to the object storage at https://object.cscs.ch/v1/AUTH_40b5d92b316940098ceb15cf46fb815e/dbcsr-artifacts/logs/build-${BUILD_NUMBER}/
* for the Pipeline use `Pipeline script from SCM` and make sure that in `Advanced sub-modules behaviours` the option `Recursively update submodules` option is enabled.
* since we have multiple CI scripts, change the `Script Path` to `.ci/daint.cscs.ch/Jenkinsfile`
* ensure that `Lightweight checkout` is disabled
* add folder-global secret text credentials under the names `swift-s3-access-key` and `swift-s3-secret-key` containing the generated AWS S3 credentials (see below)

## Object Storage setup

Again, management access is only granted to CSCS users, the bucket we use is in the `g90` project, corresponding to the ID `40b5d92b316940098ceb15cf46fb815e`, hence the URL https://object.cscs.ch/v1/AUTH_40b5d92b316940098ceb15cf46fb815e/dbcsr-artifacts for accessing it.

Use the [CSCS Documentation](https://user.cscs.ch/storage/object_storage/) to get the `swift` command working (for example using the provided `git` repository and a Python `virtualenv`).

* generate AWS S3 tokens (since the OpenStack tokens are ephemeral) using `openstack ec2 credentials create --project 40b5d92b316940098ceb15cf46fb815e`. Those are the tokens needed in the Jenkins configuration and the script below and are **linked to a specific user**. If the user account gets removed, they have to be regenerated!
* create a bucket named `dbcsr-artifacts` either in the interface, using the `swift` command or the `s3cmd` if you already have generated the AWS S3 tokens (see below)
* using the `swift` command, set the following:
```console
$ swift post -r '.r:*,.rlistings' dbcsr-artifacts  # enable anonymous (directory listings) access
$ swift post -m 'Web-Directory-Type:application/directory' dbcsr-artifacts  # if a "directory" has the mime-type application/directory, show the directory listing
$ swift post -m 'web-listings-css:listings.css' dbcsr-artifacts  # use the file `listings.css` to style the listing (currently empty)
$ swift post -m 'web-listings: true' dbcsr-artifacts  # enable directory listings
```
* create the base `logs/` "directory (script based on https://www.burgundywall.com/post/upload-minio-curl):
```bash
bucket=dbcsr-artifacts
file=logs/

host=object.cscs.ch

resource="/${bucket}/${file}"
content_type="application/directory"
date=`date -R`
_signature="PUT\n\n${content_type}\n${date}\n${resource}"
signature=`echo -en ${_signature} | openssl sha1 -hmac ${AWS_SECRET_KEY} -binary | base64`

curl -v -X PUT \
          -H "Host: $host" \
          -H "Date: ${date}" \
          -H "Content-Length: 0" \
          -H "Content-Type: ${content_type}" \
          -H "Authorization: AWS ${AWS_ACCESS_KEY}:${signature}" \
          https://$host${resource}
```

## Improvements

* We can have only one status URL from the CI on GitHub, meaning that we can't link to both the Pipeline view (live status) and the log output. One way to remedy this is to setup a (single-page) webapp in the object store (see the [OpenStack Static Web](https://docs.openstack.org/ocata/user-guide/cli-swift-static-website.html) documentation) which generates the listing **AND** provides a link to the Pipeline view.
* The listing is ugly. Update the `listings.css` to make it nicer. And maybe there is even a way to add the URL without a webapp?