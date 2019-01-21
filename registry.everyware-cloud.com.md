Our docker registry is in AWS prod account eurotech, we are using this proxy for expose publicly the registry.

Using this application we can manage the access by the db and also limiting the pull to a specific tag.

The application is in running through the fargate service of the AWS (cluster auth-ecr-proxy).
There are 2 tasks running in 2 different AZ.
Then it use the loadbalancer for expose the certificate (auth-ecr-proxy).

https://registry.everyware-cloud.com

The database is on RDS edc-infra instance, db auth_ecr_proxy.

