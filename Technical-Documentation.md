Detailed technical documentation of architecture, development, quality assurance, testing, and deployment

### The stack:
1. JRuby 9.2.8
    * JRuby is an open source implementation of Ruby that runs on a Java Virtual Machine.
    * It supports true concurrency and is highly performant.
    * It supports reusing existing Java libraries in your Ruby code.
2. Java Runtime Environment 11 or 12 (We have been developing with 11 but I see this in a dockerfile -- tomcat:9-jdk12-openjdk-oracle)
3. Ruby on Rails version 5.2.3
    * A popular, open source web framework.
4. Postgres 12
    * An open source RDBMS.
5. React 16.9.0
    * An open source JavaScript library, created by Facebook, for building user interfaces.
6. Jest 24.9
    * An open source framework for testing Javascript.
7. Minitest 5.11.3
    * Included with the rails framework, used for writing tests for Ruby on Rails.
8. SimpleCov 0.18.2
    * A code coverage tool that shows you how well you are writing your Ruby based unit tests.
9. Rubocop 0.80.0
    * A ruby static analyzer that can help you manage your team's coding guidelines.
10. ESLint 4.0.3
    * A Javascript static analyzer that can help you manage your team's coding guidelines.
11. Selenium 
    * A suite of tools used to automate browser based testing.
12. Apache Maven (Jay -version?)
    * Used for managing the projects build.
    * When used with maven's jruby9-exec-maven-plugin maven can manage rake tasks.
    * Can manage running all unit tests tools (Jest, Minitest, SimpleCov).
    * Can manage running all linters (Rubocop, ESLint).
    * Can produce a war file for deployment to any Java Application Server.
    * Can fail appropriately if anything under it's managment fails.
13. Apache Tomcat 9
    * An open source Java Application Server.