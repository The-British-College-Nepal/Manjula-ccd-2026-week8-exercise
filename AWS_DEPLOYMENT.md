# Week 8 AWS Elastic Beanstalk Deployment Evidence

Deployed `calculator-api-1.0.0.jar` to **AWS Elastic Beanstalk (Corretto 21 on Amazon Linux 2023)** and terminated the environment after testing.

- **Student Name:** Manjula Joshi
- **Student ID:** 77576093
- **AWS Region:** `ap-southeast-2` (Sydney)
- **Elastic Beanstalk URL:** `http://ccd-week8-calculator-env.eba-h6qmjpfb.ap-southeast-2.elasticbeanstalk.com` (used during testing)
- **POST `/api/calculate` Tested:** Yes. `201 Created` with `{"operation":"multiply","a":6.0,"b":7.0,"result":42.0,"timestamp":"2026-12-23T17:01:26.073068711Z"}`.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. Elastic Beanstalk reported that `Ccd-week8-calculator-env` terminated successfully.

## Reflection & Observations
1. `GET /api/{operation}` computes a result without changing the calculation history. Repeating the same GET leaves the server state unchanged. `POST /api/calculate` computes the result and adds a new timestamped history entry, so repeating the same POST can create multiple entries.
2. `RestApiClient` sent `multiply` with operands `6` and `7` to the live environment. `POST /api/calculate` returned `201` with `42.0`. `GET /api/history` returned `200` and included the same calculation and timestamp.
3. `200 OK` reports a successful read, `201 Created` confirms the POST created a history entry, and `400 Bad Request` tells the client to correct invalid input, such as an unsupported operation or division by zero.
4. I selected the JAR in Brave. Elastic Beanstalk detected it, generated a `Procfile`, and completed the deployment. The environment reported `Ok` health and ran version `app-261223_224154`.
5. The Elastic Beanstalk event log confirmed successful termination, removal of the EC2 instance from the environment, deletion of its security group, and release of its Elastic IP. After deleting the `ccd-week8-calculator` application, I verified that it no longer appeared in the Elastic Beanstalk Applications list.
