****👨🏻‍💻UI and API Test Automation Framework****

<<<<<<< HEAD
🔁 Automated UI and API tests that run in three ways: GitHub Actions, Jenkins and Docker.
=======
🔁 Automated UI and API tests with CI pipelines (GitHub Actions and Jenkins) that publish a live Allure report.
>>>>>>> d3f0e514dead65a757aebf434c6cefe4290e24c9

**📊Live test report:** https://laxmikanthreddyjitta.github.io/ui-api-test-automation-framework/

Just want to see results? Open the live report, no setup needed.

**🛠️Tech stack:**

Language       :	Java 17

UI automation  :	Selenium WebDriver

API automation :	Rest Assured

Test runner    :	TestNG

Build tool     :	Maven (Surefire plugin)

Reporting      :	Allure Report

CI/CD          :	GitHub Actions, GitHub Pages, Jenkins
<<<<<<< HEAD

Containers     :  Docker
=======
>>>>>>> d3f0e514dead65a757aebf434c6cefe4290e24c9

**☑️What is tested:**

UI tests on automationexercise.com (4 tests)

1) User registration
2) Login with invalid credentials
3) Product search
4) Add product to cart

API tests on restful-api.dev (7 tests)

1) GET all objects
2) POST: create an object
4) GET: fetch the object by id
5) PUT: replace the object
6) PATCH: update part of the object
7) DELETE: remove the object
8) GET: confirm the deleted object returns 404

Tests are grouped in the report by epic, feature and severity using Allure annotations.

**🔗Project structure:**

.github/workflows/tests.yml        : CI pipeline (GitHub Actions)

src/test/java/com/ecommerce/qa/ui  : UI tests (Selenium)

src/test/java/com/ecommerce/qa/api : API tests (Rest Assured)

testng.xml                         : Test suite configuration

pom.xml                            : Dependencies and plugin setup

Jenkinsfile                        : Jenkins pipeline

<<<<<<< HEAD
Dockerfile                         : Container image for running the tests

=======
>>>>>>> d3f0e514dead65a757aebf434c6cefe4290e24c9
**How it works:**

**GitHub Actions (public report):**

--> A push to main starts the GitHub Actions workflow.

--> The workflow sets up Java, then runs mvn clean test with Chrome in headless mode.

--> Maven's Surefire plugin runs testng.xml, which runs the UI and API tests.

--> The Allure report is built and published to GitHub Pages, even if some tests fail.

<<<<<<< HEAD
**Jenkins (local pipeline):**

The 'Jenkinsfile' runs the same tests on a local Jenkins server. It checks GitHub for new commits, runs 'mvn clean test', and publishes the Allure report inside Jenkins.

**Docker:**

The 'Dockerfile' packages Java, Maven and Chrome with the project, so the full suite runs the same way on any machine with Docker. Chrome runs headless inside the container.

**🎯Challenges solved:**
=======
**Jenkins (local pipeline)**

The 'Jenkinsfile' runs the same tests on a local Jenkins server. It checks GitHub for new commits, runs 'mvn clean test', and publishes the Allure report inside Jenkins.

**🎯Challenges solved**
>>>>>>> d3f0e514dead65a757aebf434c6cefe4290e24c9

❖ Flaky UI clicks: ads on the demo site covered buttons, so clicks failed in some runs. Fixed by clicking through JavaScript.

❖ Chrome crashing on CI: the CI machine has no screen. Fixed by running Chrome headless when the CI environment variable is set.

❖ Rate-limited public API: the API has a daily limit, a reminder that test stability depends on the system under test as well as the test code.

❖ Flaky test across environments: one UI test failed once inside the container and passed on a rerun with no code change. Running the same suite in several environments helped expose it.

**🙎Author:**

Laxmikanth Reddy Jitta

https://www.linkedin.com/in/laxmikanth-reddy-jitta-12189b1a1/
