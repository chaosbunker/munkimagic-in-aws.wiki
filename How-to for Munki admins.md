#### Add AWS profile
`aws configure --profile munkiadmin`

Enter Access and Secret Key for IAM User 'MunkiAdmin'


#### Overview of targets
```
$ make help

> Help

  make env    →  Set environment

  make setup  →  Clone munki git repository into

                 /Users/drodewyk/Documents/Munki-2.0/munki-admin/<repo_name>/

  make reset  →  Reset environment
```

#### Set up Munki repository

The entire process can be seen [here](https://asciinema.org/a/214827)

1. Clone munkimagic-MunkiAdmin repository
	```
	git clone https://github.com/chaosbunker/munkimagic-MunkiAdmin && cd munkimagic-MunkiAdmin
	```

2. Set environment

	The following variables need to be set:
	- aws_profile (e.g. munkiadmin)
	- aws_region (e.g eu-west-1)
	- name (Your Name, for local git config)
	- email (Your E-Mail, for local git config)
	- munki_stack (The name of the main munki stack)
	- munki_repo (CodeCommit repository name)
	- munki_s3_bucket (Name of munki S3 bucket that servers munki clients)

2. Set up munki repository
	```
	make setup
	```
	The munki repository will be set up and cloned into a directory within `munkimagic-MunkiAdmin`.

3. Open repository in MunkiAdmin.app, make and save changes

5. Update munki bucket (push changes and trigger pipeline)

	```
	make update
	```
	This will 

	- commit changes
	- pull changes
	- push changes
	- sync pkgs to munki bucket
	- monitor the pipeline until it successfully ran through

After `make update` finished, Munki clients can retrieve updated manifests and packages.