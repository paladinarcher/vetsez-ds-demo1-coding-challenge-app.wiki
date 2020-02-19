# Architect
Architecture is built for release on Demand and operability
(Describe architecture and show that it does that pg42)
# Synthesize 
The program backlog is a collection of minimum marketable features created using BDD and prioritized using WSJF
(pg45)
# Develop
Code is checked in multiple times per day; **tests are written before**
**code (TDD)**; pair work and other Built-in quality practices are the
norm. We use git/github/issue tracking/check in code multiple times a day/etc. Used to being on calls with others developing functions in tandem. 
(pg 53)
# Build
Builds run on every commit; builds include static code analysis and
security testing; gated commits prevent defects from entering the
version control; dev branches are merged to trunk on every commit. Talk about the jenkins build, docker images, clusters, etc. 
(pg 57)
# Test End-To-End
Successful builds trigger automatic deployment to production-like test
environments; all tests are automated; tests run in parallel and changes are
fully validated after every commit. State how Jenkins fulfills this. 
(pg 61)
# Stage
Stories, changes and infrastructure are auto-deployed to a staging
environment, and deployment is validated. Verify and demo. 
(pg 64)
# Deploy
Features are deployed continuously throughout each iteration; Dev teams
initiate deployments directly via continuous delivery pipeline tools;
release is completely decoupled from deployment; dark releases
are the norm. 
(pg72)
# Verify
Automated production tests run on an ongoing basis and feed monitoring
systems; failed deployments can be rolled back instantly or fixed forward
through the entire continuous delivery pipeline.
(74)
# Monitor
Federated monitoring platform provides one-stop access to full-stack insights;
data is used to gauge system performance and business value.
(77)
# Respond
Our monitoring systems alert us to dangerous conditions based on carefully designed
tolerance thresholds; Developers are responsible for supporting their own code and proactively issue fixes through the pipeline before users are affected.
(81)
# Release
Deployed features can be released to individual segments of the user
population; feature toggles are refactored when no longer used.
(86)