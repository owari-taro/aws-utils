# AWS utilities

Small shell utilities for AWS workflows.

## Upload a Git archive to S3

`scripts/upload-git-archive.sh` creates a ZIP of a committed Git tree with
`git archive` and streams it to an S3 object using the AWS CLI:

```bash
chmod +x scripts/upload-git-archive.sh
./scripts/upload-git-archive.sh s3://my-bucket/security-review/app.zip
```

By default, the script archives `HEAD`. Pass a full or abbreviated commit ID
as the second argument to archive a specific commit:

```bash
./scripts/upload-git-archive.sh s3://my-bucket/security-review/app.zip 0123456789abcdef
```

Only files in the selected commit are included. Uncommitted changes,
untracked files, and Git metadata are not included. Commit desired changes
before running the script.

The script requires Git and AWS CLI v2, and uses the AWS CLI's configured
credentials and region. The caller needs permission to upload to the target
object, typically `s3:PutObject` for that bucket/key. This command only uploads
the source archive; it does not start an AWS Security Agent review.