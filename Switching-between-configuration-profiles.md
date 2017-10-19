**Why this is needed**

Sometimes I need to create multiple gcloud configurations on the same machine (e.g. one for work and one for side-projects).


**Useful commands**

To see available configurations:
`gcloud config configurations list`

To switch to your configuration:
`gcloud config configurations activate illia-bbm1`

Once switched, you can see the config list like this:
`gcloud config list`


To create a new configuration:
`gcloud init`