JobLog is a job application tracker which allows custom tagging of applications and AI features (automatic creation from a job advert listing URL).

This project is a practice exercise for Java, Spring Boot and Docker, built without agentic coding tools for practice/learning purposes. I use Claude Code and similar for work and other projects.

It is deployed to my VPS at: https://joblog.andycknight.com. My VPS has one Postgres database and nginx instance shared between many projects, so the production Docker configuration for this project does not include a database.