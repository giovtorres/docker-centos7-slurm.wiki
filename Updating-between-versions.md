### Updating the container between Slurm versions

Slurm keeps all but the latest versions on the downloads page in a `/archive/` location.  Therefore, I need to update the URL so that a user can checkout a tag and build locally.

For example, if the current master is at Slurm version 17.02.5 and I want to update to 17.02.6, I need to do the following:

#### Update the URL 
```
perl -p -i -e 's/downloads\/latest/downloads\/archive/' Dockerfile
```

#### Commit the change
```
git add Dockerfile && git commit -m 'Updated URL'
```

#### Delete the current latest remote and local tag
```
git push --delete origin 17.02.5
git tag --delete 17.02.5
```

#### Re-add tag to latest commit
```
git tag 17.02.5
```

#### Update Dockerfile for 17.02.6

Update the `SLURM_VERSION` environment variable, and grab the MD5 sum.  The ENV lines should look like this:
```
ENV SLURM_VERSION 17.02.6
ENV SLURM_DOWNLOAD_MD5 93d5afd7a18680923b08aefa528ba9db
ENV SLURM_DOWNLOAD_URL https://www.schedmd.com/downloads/latest/slurm-"$SLURM_VERSION".tar.bz2
```
> Note: the URL points to `/latest/` and not `/archive/`

#### Commit, tag and push
```
git add Dockerfile
git commit -m 'Updated Slurm to 17.02.6'
git tag 17.02.6
git push
git push --tags
```

## Script
```
export OLDSLURM=
export NEWSLURM=
perl -p -i -e 's/downloads\/latest/downloads\/archive/' Dockerfile
git add Dockerfile && git commit -m 'Updated URL'
git push --delete origin $OLDSLURM
git tag --delete $OLDSLURM
git tag $OLDSLURM
```
Make edits and then:

```
git add Dockerfile
git commit -m 'Updated Slurm to $NEWSLURM'
git tag $NEWSLURM
git push
git push --tags
```