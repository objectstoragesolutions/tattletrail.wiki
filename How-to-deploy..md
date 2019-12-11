For successful deployment you should notice several things. Tattletrail application is use Redis database.

To build and run app you can use docker-compose.

You as admin should set-up several environment variables which are critical for Tattletrail to be sure that app will run smoothly.

You should set them using env. configuration file. Create this file in the same folder, where docker-compose file is. By default docker-compose file will search for conf. file with name 'default.env'. Change name in docker-compose file if needed.

***

Required application variables:
 * SMTP_CLIENT=${SMTP_CLIENT}
 * SMTP_PORT=${SMTP_PORT}
 * SMTP_LOGIN=${SMTP_LOGIN}
 * SMTP_PASS=${SMTP_PASS}
 * SMTP_EMAIL_ADDRESS=${SMTP_EMAIL_ADDRESS}
 * SMTP_EMAIL_NAME=${SMTP_EMAIL_NAME}
 * Redis_URL=${Redis_URL}
 * Redis_PASS=${Redis_PASS}

[Environment variables as file](https://prnt.sc/q9a04y)

How to set them you to decide. But they are important for proper data saving / retrieving and email notification process.
