### Local Development
Create a file `.env.local` in the root directory of the project with the following environment variables:

- NEXTAUTH_URL=http://localhost:3000
- SECRET=19wO3or8pnrjhsh57ffm0HV6cD80xZHsIuy52ZjOY9J
- DATAVERSE_SERVER_URL=https://dv.dev-aws.qdr.org (The base URL of the Dataverse API)
- DATAVERSE_SITE_URL=https://dev-aws.qdr.org (The base URL of the Dataverse website)
- HYPOTHESIS_SERVER_URL=https://api.hypothes.is
- ARCORE_SERVER_URL=http://172.30.8.231:11111
- HYPOTHESIS_ATI_STAGING_GROUP_ID=AKxYR7nd
- ADMIN_HYPOTHESIS_API_TOKEN=`<admin-hypothesis-api-token>` (The Hypothesis API token for the QDR author)

### Production Deployment

- NEXTAUTH_URL=https://anno-rep.org
- SECRET=`<any long string>`
- DATAVERSE_SERVER_URL=`accessible-qdr-dataverse-url` (The base URL of the Dataverse API)
- DATAVERSE_SITE_URL=`accessible-qdr-site-url` (The base URL of the Dataverse website)
- HYPOTHESIS_SERVER_URL=https://api.hypothes.is
- ARCORE_SERVER_URL=`arcore-server-url`
- HYPOTHESIS_ATI_STAGING_GROUP_ID=AKxYR7nd
- ADMIN_HYPOTHESIS_API_TOKEN=`<admin-hypothesis-api-token>` (The Hypothesis API token for the QDR author)